# Display Composition Implementation Plan

**Status:** draft for review | **Scope:** AROS graphics subsystem, screen and window composition | **Trees:** `rom/hidds/gfx`, `rom/graphics`, `rom/hyperlayers`, `rom/intuition`, `workbench/devs/monitors/Compositor`, display drivers

This page defines the final architecture for composition in AROS, the classes and interfaces that implement it, who owns each object and decision, and the phased work to get there from the current tree. It merges the screen-level composition proposal with the composited-layers (window-level) design, which share one compositor.

---

## 1. Goals

1. **Composition is a service of the Display.** Every `Hidd_Display` object owns a compositor. graphics.library and Intuition never talk to a compositor directly.
2. **One compositor, two levels.** The same compositor composes whole screens (ViewPorts) and composited layers (windows) inside them, through one request model.
3. **Hardware where possible, software where not.** A display advertises scan-out *planes* with their constraints. The compositor assigns composition requests to planes and blits the remainder. The base Display is a one-plane display, so every existing driver keeps working unchanged.
4. **AmigaOS semantics are preserved.** Simple, smart and super-bitmap windows behave as before. Composited and alpha windows are opt-in. The screen bitmap remains authoritative for code that addresses it directly. Classic chipset displays degrade to today's behaviour.
5. **No upward dependencies.** The compositor does not open intuition.library. layers.library stays a geometry manager. Drivers never see Intuition or layers structures.

---

## 2. Final architecture

### 2.1 Levels and ownership

```
    Intuition                              policy: which screens and windows exist,
      |-- screens --> ViewPorts            their order, position, opacity, flags
      '-- windows --> Layers
            |
    layers.library                         geometry: visible/occluding shapes,
            |                              composited-layer surfaces
            v
    graphics.library                       glue: builds HIDD_ViewPortData chains per
            |                              display, carries CompositeRequests, owns
            |                              framebuffer bookkeeping
            v
   +------------------ Hidd_Display (one per output) ---------------------------------+
   |  owns: DMEnum, Compositor, framebuffer, cursor, planes                           |
   |                                                                                  |
   |   Hidd_Compositor (policy)          Planes (mechanism, part of Hidd_Display)     |
   |   base = hybrid plane/blit          GetPlaneInfo / CommitPlanes / WaitLatch      |
   |   driver may subclass               base = one primary plane (== Show)           |
   +----------------------------------------------------------------------------------+
            |
            v
    Hidd_Gfx (driver)                      blits: CopyBox, CopyBoxMasked, CopyBoxAlpha
```

| Object / decision | Owner | Created by | Lifetime |
|---|---|---|---|
| `Hidd_Display` object | driver (`Hidd_Gfx` subclass) | driver `New` | driver |
| `Hidd_DMEnum` | Display | `Display::New` | Display |
| `Hidd_Compositor` object | **Display** | `Display::New` (driver class via `aHidd_Display_CompositorClass`, else base class) | Display |
| Framebuffer bitmap | Display (attribute), created by graphics.library today -> moves to Display | `Display::New` when `FrameBufferType != None` | Display |
| Plane set and constraints | Display (driver subclass) | static per hardware | Display |
| Composition policy (which request goes to which plane, what is blitted, mode policy) | Compositor | - | - |
| Screen stack, screen offsets, composition flags per screen | Intuition | `OpenScreen`, `ScreenPosition`, `RethinkDisplay` | - |
| Window stack, layer shapes, composited-layer surfaces | layers.library | `CreateLayerTagList` | layer |
| Per-display `HIDD_ViewPortData` chain and its `CompositeRequest`s | graphics.library | `MakeVPort`/`MrgCop`, layer notifications | ViewPort / layer |
| Damage propagation | base `Hidd_BitMap` -> its Display's compositor | `UpdateRect` | - |
| Software cursor | Display | - | - |

Rules that follow:

* **graphics.library calls `HIDD_Display_*` only.** `compositor_LoadViewPorts`, `compositor_ScrollBitMap`, `compositor_UpdateBitMap`, `DF_SoftComposit`, `compositor_Install/Setup` and the `display_compositor` field are removed.
* **The compositor is reached only through its Display.** Nothing outside `rom/hidds/gfx` and driver subclasses holds a compositor pointer.
* **Drivers implement planes, not composition.** A driver that composes in hardware describes planes; it does not implement `ShowViewPorts` any more (kept for the transition only).
* **Intuition supplies per-screen and per-window composition parameters as data** (`VideoControl` tags on the ViewPort, `LA_*` tags on the layer), never by being queried.

### 2.2 Data model: one composition request

Terminology: a **surface** is the bitmap of a composited layer (a window) presented inside its screen. An **overlay** is only ever a hardware plane type (`vHidd_Plane_Overlay`), never a window; the two words are not interchangeable anywhere in this plan.

A single request structure describes anything the compositor places on a display, whether a whole screen bitmap or a composited layer surface:

```c
/* <hidd/gfx.h> */
struct HIDD_CompositeRequest
{
    struct HIDD_CompositeRequest *Next;   /* back to front within the parent */
    OOP_Object        *BitMap;            /* HIDD bitmap object to show */
    struct Rectangle   Src;               /* source rectangle in BitMap */
    struct Rectangle   Dest;              /* destination in display pixels; != Src size = scale */
    struct Region     *Shape;             /* display relative, NULL = Dest rectangle */
    UBYTE              Opacity;           /* 0..255 constant alpha */
    UBYTE              AlphaMode;         /* vHidd_CompAlpha_None | Fixed | PerPixel */
    UWORD              Flags;             /* CRF_OPAQUE, CRF_PLANE_OK, CRF_PLANE_REQUIRED, CRF_SCALED */
    ULONG              ZOrder;
    APTR               UserData;          /* compositor private */
};

struct HIDD_ViewPortData              /* existing, extended */
{
    struct HIDD_ViewPortData     *Next;
    OOP_Object                   *Bitmap;
    struct ViewPortExtra         *vpe;
    APTR                          UserData;
    OOP_Object                   *PreviousBitmap;
    ULONG                         Flags;
    /* new */
    ULONG                         CompFlags;      /* COMPF_* for this screen, from Intuition */
    struct Hook                  *PreAlphaHook;   /* SA_AlphaPreCompositingHook */
    struct HIDD_CompositeRequest *Surfaces;       /* composited layer surfaces of this screen */
};
```

The screen itself is implicitly a request (`Bitmap`, `DxOffset/DyOffset`, `CompFlags`); surfaces (composited layers) are explicit requests relative to the screen. The compositor flattens both into one Z-ordered list per display.

### 2.3 Composition pipeline

1. **Collect.** `graphics.library` builds the per-display `HIDD_ViewPortData` chain (`MrgCop`) and attaches each screen's surface list by reference (owned by the screen's `Layer_Info`).
2. **Submit.** `LoadView` -> `HIDD_Display_ShowViewPorts(chain)`. Position changes -> `HIDD_Display_ViewPortPositionChange`. Surface structure changes -> `HIDD_Display_SurfaceStackChanged`. Content changes -> `HIDD_BM_UpdateRect` on the bitmap, which the base BitMap class forwards to its Display's compositor.
3. **Decide.** The compositor flattens requests, walks front to back, and for each request picks the highest free plane whose `HIDD_PlaneInfo` constraints it satisfies (format, scale range, alignment, z range, alpha mode, memory). Requests that get no plane are rendered by blit into the *composed bitmap*, which occupies the lowest plane. Passthrough is the degenerate case: one opaque request, one primary plane.
4. **Commit.** `HIDD_Display_CommitPlanes(states, count, flags)` applies all plane changes atomically at the next vblank. Blitted regions are updated by damage before the commit.
5. **Report.** The compositor publishes the committed state through `aHidd_Compositor_*` attributes so the Display can answer `DisplayToBMCoords`/`BMToDisplayCoords` and `COMPF_SCALE` generically.

Mode policy is a compositor attribute: `FollowTop` (today, the display switches to the frontmost screen's mode) or `Native` (keep the panel's mode and scale screens into it). Default is `Native` when any plane can scale.

---

## 3. Class specifications

Interface and attribute names follow the existing `gfx.conf` conventions. **New** marks additions; **Moved** marks items relocated from elsewhere; **Removed** marks deletions.

### 3.1 `Hidd_Display` (`CLID_Hidd_Display`, `rom/hidds/gfx/gfx_displayclass.c`)

Owner of composition for one output.

**Attributes**

| Attribute | Access | Status | Meaning |
|---|---|---|---|
| `aHidd_Display_Compositor` | `..G` | existing, becomes read-only | the compositor object; always non-NULL after `New` |
| `aHidd_Display_CompositorClass` | `I..` | **New** | driver supplies a compositor subclass; default base class |
| `aHidd_Display_PlaneCount` | `..G` | **New** | number of scan-out planes; base = 1 |
| `aHidd_Display_VBlankCount` | `..G` | **New** | frame counter, 0 if unknown |
| `aHidd_Display_FrameBuffer` | `.SG` | existing | unchanged |
| `aHidd_Display_DMEnumerator`, `GfxHidd`, `SpriteTypes`, `DPMSLevel`, `ConnectorType/ID`, ... | | existing | unchanged |

**Methods**

| Method | Status | Base implementation |
|---|---|---|
| `ShowViewPorts(data)` | existing, semantics change | hands the chain to the compositor; **never returns FALSE** |
| `ViewPortPositionChange(vpd, SIPTR *x, SIPTR *y)` | **New** | compositor validates and applies; returns TRUE if composing |
| `SurfaceStackChanged(vpd)` | **New** | compositor re-flattens that screen's surfaces |
| `GetPlaneInfo(ULONG idx, struct HIDD_PlaneInfo *, ULONG len)` | **New** | one primary plane: any displayable format, unity scale, opaque only |
| `CommitPlanes(struct HIDD_PlaneState *, ULONG count, ULONG flags)` | **New** | one plane: equivalent to `Show(state[0].BitMap)` |
| `WaitLatch()` | **New** | returns immediately |
| `DisplayToBMCoords` / `BMToDisplayCoords` | existing | computed from committed plane state (scaled requests), identity otherwise |
| `ModeProperties` | existing | `CompositionFlags` filled from the compositor's capabilities |
| `Show(bitmap, flags)` | existing | kept as the one-plane commit primitive; drivers still override it |
| `SetCursorShape/Pos/Visible` | existing | prefer a `Cursor` plane when present, else software cursor |
| `MakeViewPort`, `InitViewPorts`, `DeinitViewPort` | existing | unchanged (copper-list style hooks) |

**Removed:** the cached `mid_CompositorSetCursorShape/Visible/Pos` fields in `HIDDDisplayData` (`gfx_display.h`). They date from the 2026 split design, in which the Display was to delegate the software mouse pointer to its compositor and `Display::Set` cached the compositor's three cursor method IDs for the hot path. That delegation was never implemented: the merged tree renders the software cursor inside the Display class itself (the `cursor_*` functions in `gfx_displayclass.c`), the compositor interface has no cursor methods, and nothing reads the fields. The final architecture keeps the cursor a Display responsibility, backed by a `Cursor` plane where the hardware offers one, so the compositor will not own it later either. The fields are dead by design, not merely unused.

```c
struct HIDD_PlaneInfo
{
    ULONG   Type;          /* vHidd_Plane_Primary | vHidd_Plane_Overlay | vHidd_Plane_Cursor */
    ULONG   ZMin, ZMax;
    ULONG   PixFmtMask;    /* bit per vHidd_StdPixFmt_* */
    ULONG   ScaleMin, ScaleMax;   /* 16.16; 0x10000/0x10000 = unity only */
    ULONG   AlphaModes;    /* bit per vHidd_CompAlpha_* */
    UWORD   PosAlignX, PosAlignY;
    UWORD   MaxWidth, MaxHeight;
    ULONG   Flags;         /* PIF_NEEDS_DISPLAYMEM, PIF_FULL_WIDTH_ONLY, PIF_VSPLIT_ONLY */
};

struct HIDD_PlaneState
{
    ULONG            Plane;
    OOP_Object      *BitMap;        /* NULL = disable */
    struct Rectangle Src, Dest;
    UBYTE            Opacity;
    UBYTE            AlphaMode;
    ULONG            ZOrder;
};
/* CommitPlanes flags */
#define fHidd_Commit_NoWait   (1 << 0)
#define fHidd_Commit_Test     (1 << 1)   /* validate only */
```

### 3.2 `Hidd_Compositor` (`CLID_Hidd_Compositor`, **Moved** to `rom/hidds/gfx/gfx_compositorclass.c`)

The policy object. Base class is the hybrid plane/blit compositor; it is the current software compositor with its intuition.library dependency removed and plane assignment added. Drivers may subclass to override policy (e.g. amigavideo's copper-list stacking).

**Interface:** `hidd.gfx.compositor` (`IID_Hidd_Compositor`) is kept. The single definition is the system header; the driver-private copies of the interface in nouveau, IntelGMA and amigavideo, which carry an older and incompatible method table under the same string, are removed or rebased onto this definition (WP0.7), so one IID means one method table.

**Attributes**

| Attribute | Access | Meaning |
|---|---|---|
| `aHidd_Compositor_Display` | `I..` | owning Display |
| `aHidd_Compositor_Capabilities` | `..G` | `COMPF_*` the implementation can honour on this display (derived from planes + blit ability) |
| `aHidd_Compositor_State` | `ISG` | enabled subset (prefs) |
| `aHidd_Compositor_ModePolicy` | `ISG` | `FollowTop` / `Native` |
| `aHidd_Compositor_BackFillHook` | `ISG` | void-area fill |
| `aHidd_Compositor_Active` | `..G` | TRUE when more than passthrough is in effect |
| `aHidd_Compositor_ComposedBitMap` | `..G` | the blit target occupying the lowest plane, or NULL |

**Methods**

| Method | Role |
|---|---|
| `StackChanged(struct HIDD_ViewPortData *, BOOL *active)` | new chain; flatten, assign planes, redraw, commit |
| `SurfaceStackChanged(struct HIDD_ViewPortData *)` | surfaces of one screen changed |
| `PositionChange(OOP_Object *bm, SIPTR *x, SIPTR *y)` | validate/apply a screen offset |
| `RectChanged(OOP_Object *bm, x, y, w, h)` | damage on a bitmap; no-op for plane-scanned bitmaps |
| `BitMapValidate(struct BitMap *)`, `BitMapEnable(struct BitMap *)` | custom screen bitmaps (existing) |
| `DisplayChanged()` | display bounds/mode changed (replaces the never-implemented `DisplayRectChanged`) |

**Removed, and why:**

* `aHidd_Compositor_DisplayID` and `aHidd_Compositor_FrameBuffer` as init tags. Today graphics.library passes these because it creates the compositor and is the only party that knows the display's ID base and framebuffer object (`compositor_Setup`, `graphics_compositor.c`). Once the Display creates its own compositor (section 3.1), both values are the Display's own state: the framebuffer is `aHidd_Display_FrameBuffer`, and the ID base is needed only to allocate the composed bitmap with a valid DisplayID, which the compositor can request from its Display. Keeping them as tags would leave two sources of truth for values the Display already owns.
* `GetAttr(SA_CompositingFlags, screen)` and `GetAttr(SA_AlphaPreCompositingHook, screen)` in `StackChanged`. The compositor currently finds the Intuition `Screen` behind each bitmap and asks it for the per-screen flags and hook. That is an upward dependency from a HIDD onto Intuition, it only works for bitmaps that belong to a screen, and it is why the compositor has to open intuition.library at all. In the final model those values arrive as data in `HIDD_ViewPortData.CompFlags` and `PreAlphaHook`, filled by graphics.library from the ViewPort (section 3.6), so any client that builds a View gets the same behaviour whether or not Intuition is involved.
* `OpenLibrary("intuition.library")`. With the two queries above gone, the compositor has no remaining use for Intuition. Dropping the open removes the only upward link from `gfx.hidd` to Intuition, which is required for the class to live in ROM alongside graphics.library and to initialise before Intuition does (gfx.hidd resident priority 66 against Intuition's 15).

### 3.3 `Hidd_BitMap` (`rom/hidds/gfx/gfx_bitmapclass.c`)

| Item | Status | Change |
|---|---|---|
| `UpdateRect` | existing | base implementation forwards to `aHidd_BitMap_Display`'s compositor `RectChanged` when the bitmap is on display; drivers' overrides call super |
| `aHidd_BitMap_LeftEdge/TopEdge` | existing | remain the screen offset store |
| `aHidd_BitMap_Compositable`, `Displayable` | existing | unchanged |

### 3.4 `Hidd_Gfx` (`rom/hidds/gfx/gfx_hiddclass.c`)

| Method | Status |
|---|---|
| `CopyBox`, `CopyBoxMasked` | existing |
| `CopyBoxAlpha(src, sx, sy, dst, dx, dy, w, h, opacity, gc)` | **Done** (landed 2026-09). Correct source-over including destination alpha; drivers with accelerated `PutAlphaImage` get it for free |

### 3.5 layers.library (`rom/hyperlayers`)

A fourth layer kind, **composited**, alongside SIMPLE/SMART/SUPER. Private data:

```c
struct IntLayer {
    struct Layer    lay;
    struct Hook    *shapehook;
    IPTR            window;
    ULONG           intflags;        /* + INTFLAG_COMPOSITED, INTFLAG_ALPHA, INTFLAG_PRESENT_PENDING */
    struct RastPort rp;
    struct BitMap  *surface;         /* Done: LAYERS_BACKING_SURFACE; becomes mandatory for composited */
    WORD            surfw, surfh;
    struct Region  *occludeshape;    /* New: what this layer hides from layers behind */
    UBYTE           opacity;         /* New */
    struct HIDD_CompositeRequest request;  /* New: this layer's entry in the screen's surface list */
};
```

| Item | Status | Change |
|---|---|---|
| `LAYERS_BACKING_SURFACE` | **Done** (commit d37d20f52c, default off) | one layer-sized bitmap per smart layer; hidden ClipRects are views (`CR_SHAREDBITMAP`, `CR_BMOFFX/Y`) |
| `LAYERCOMPOSITED` flag bit (`Layer.Flags` bit 3) | **New**, public (`graphics/clip.h`) | graphics.library needs it to pick the offset formula |
| Tags `LA_Composited`, `LA_Opacity`, `LA_AlphaSurface`, `LA_SurfaceBitMap` | **New** (`graphics/layersext.h`, AROS range) | |
| `SHAPEHOOKACTION_OPAQUEREGION` | **New** | shape hook may declare the opaque sub-region of a translucent layer |
| `IsLayerHitable(layer, x, y)` LVO | **New** (after `CollectPixelsLayer`, MorphOS position) | alpha-aware hit test |
| ClipRect contract for composited layers | **New** | exactly one hidden ClipRect covering `bounds`, `BitMap = surface` |
| `occludeshape` in the seven Z-walks | **New** | translucent layers do not occlude |
| Presenter notifications | **New** | `GfxBase->gb_LayerSurfaceChanged(layer)` at end of Create/Delete/MoveSize/MoveToFront/Behind/ChangeVisibility/ChangeShape for composited layers, replacing `_BackupPartsOfLayer`/`_ShowPartsOfLayer` pixel shuffling |
| Fallback | **New** | surface allocation failure or display without compositor -> SMART |

### 3.6 graphics.library (`rom/graphics`)

| Item | Status | Change |
|---|---|---|
| `display_LoadViewPorts` | shrink | `HIDD_Display_ShowViewPorts` + framebuffer bookkeeping only |
| `ScrollVPort` | change | `HIDD_Display_ViewPortPositionChange` |
| `update_bitmap()` | shrink | `HIDD_BM_UpdateRect` only |
| `graphics_compositor.c/.h`, `DF_SoftComposit`, `compositorClass`, `display_compositor` | **Removed** | ownership moves to Display |
| `getdisplayinfodata.c` `DimensionInfo.reserved[0]` | change | capabilities/state from `aHidd_Compositor_Capabilities/State` of the display's compositor, always |
| `VideoControl()` | **New tags** | `VTAG_COMPFLAGS_SET/GET`, `VTAG_PREALPHAHOOK_SET/GET` stored in `ViewPortExtra`, copied into `HIDD_ViewPortData` by `MrgCop` |
| `gb_LayerSurfaceChanged` | **New** private entry | builds/updates the layer's `HIDD_CompositeRequest` and calls `HIDD_Display_SurfaceStackChanged` |
| `do_render_with_gc`, `do_pixel_func`, `MoveRaster`, `BltRastPortBitMap` | change | layer-relative offset formula when `LAYERCOMPOSITED` |
| `BltBitMapAlpha()` | **New** public LVO | application access to `CopyBoxAlpha` |
| `MakeVPort` | unchanged | |

### 3.7 Intuition (`rom/intuition`)

| Item | Change |
|---|---|
| `OpenScreen` | writes `SA_CompositingFlags`/`SA_AlphaPreCompositingHook` to the ViewPort via `VideoControl`; `SpecialFlags` widened to `ULONG` so `COMPF_SAME` and future bits fit |
| `OpenWindow` | `WA_Opaqueness` (AmigaOS 4 name), `WA_AlphaSurface` -> `LA_Opacity`, `LA_AlphaSurface`, `LA_Composited`; composited windows report smart-refresh semantics for `IDCMP_REFRESHWINDOW` |
| Hit testing | `WhichLayer` -> `IsLayerHitable` policy for alpha-surface windows |
| `SA_CompositingLayers`, `SA_OpacitySupport`, `SA_SourceAlphaSupport` | report real values from the display's compositor capabilities |
| Monitor class | `DisplayToBMCoords`/`BMToDisplayCoords` stay as the single coordinate path (PR 1639 `COMPF_SCALE` handling unchanged) |
| Appearance prefs | capability mask gains `SCALE`; absent prefs variable = composition **off** |

### 3.8 Drivers

| Driver | Final shape |
|---|---|
| **All** | `Hidd_Display` subclass describes planes (default: none, base one-plane). `ShowViewPorts` overrides removed once the compositor is in place. |
| **vcgfx** (Pi, HVS) | planes: primary (XRGB/RGB565, unity or upscale), overlay (32bpp, upscale, fixed/per-pixel alpha on HVS5+), cursor. `CommitPlanes` -> display-list author (`hvs_build_list`) + `DISPLIST` repoint; `WaitLatch` -> `vc4_hvs_latch_wait`. Private `aHidd_VideoCoreGfxBitMap_Overlay` retired; vc4gallium requests a plane through the public API. |
| **vmwaresvga / amdgpu / nouveau** (DRM) | planes from `drmModeGetPlaneResources`; `CommitPlanes` -> `DRM_IOCTL_MODE_ATOMIC` (already routed in `arosdrm.c`). nouveau's private compositor deleted. |
| **IntelGMA** | planes: one per pipe + cursor; private compositor retired onto the base hybrid (flip when one request, blit otherwise). |
| **amigavideo** | `Hidd_Compositor` subclass keeps the copper-list stacking; planes report `PIF_VSPLIT_ONLY | PIF_FULL_WIDTH_ONLY`. Class made non-public. |
| **Hosted SDL/X11** | optional plane emulation with host textures for API validation. |
| **vesagfx, vgagfx, efifb, fbgfx, p96gfx, sagagfx, sm502, linuxfb, wingdi** | no changes; base one-plane display, software composition as today. |

---

## 4. Work packages

Status key: DONE, WIP (in progress), TODO. Each package should leave both `pc-x86_64` and `linux-x86_64` building and the desktop smoke test passing.

### WP0 - Prerequisites and hygiene

| # | Task | Status |
|---|---|---|
| 0.1 | `Hidd_Gfx::CopyBoxAlpha` with correct destination alpha; `PutAlphaImage` destination-alpha fix | DONE |
| 0.2 | Software compositor blends via `CopyBoxAlpha`; ARGB custom screen bitmaps stamped in `BitMapEnable` | DONE |
| 0.3 | nouveau composes through the system compositor (`NOUVEAU_PRIVATE_COMPOSITOR 0`); verified on hardware | DONE |
| 0.4 | OOP metaclass dispatch bounds-checks method IDs | DONE |
| 0.5 | layers: ClipRect content offsets, shared views, `LAYERS_BACKING_SURFACE` | DONE |
| 0.6 | Intuition `COMPF_SCALE` / `SF_ScaledCoords` coordinate conversion (PR 1639) | DONE |
| 0.7 | Delete nouveau's private compositor source; rebase the IntelGMA and amigavideo compositor classes onto the system interface definition and make them non-public, so `hidd.gfx.compositor` has exactly one method table | TODO |
| 0.8 | `compositor_startup.c`: test for the system class identity, not any class of that name (m68k double-start bug) | TODO |
| 0.9 | Remove dead `mid_CompositorSetCursor*`; drop or implement `DisplayRectChanged` | TODO |
| 0.10 | `IntScreen.SpecialFlags` -> `ULONG`; prefs: `SCALE` in mask, absent variable = off | TODO |
| 0.11 | Fix the layers defects listed in the study section 5 that touch this path (`SA_BackFill` never reaching the root layer, `BeginRefresh` `EndUpdate` on failure, `CollectPixelsLayer` slips) | TODO |

### WP1 - Display owns the compositor (behaviour neutral)

| # | Task |
|---|---|
| 1.1 | `Display::New` attaches a compositor (`aHidd_Display_CompositorClass` / base class); `aHidd_Display_Compositor` read-only |
| 1.2 | Base `ShowViewPorts` routes to the compositor; passthrough -> `Show` |
| 1.3 | `HIDD_Display_ViewPortPositionChange`; `ScrollVPort` uses it |
| 1.4 | Base `BitMap::UpdateRect` forwards damage to the Display's compositor; `update_bitmap()` reduced |
| 1.5 | Remove `graphics_compositor.c/.h`, `DF_SoftComposit`, `compositor_Install/Setup`; `AddDisplayDriverA` compositor magic removed; `Devs/Monitors/Compositor` reduced to prefs shim or deleted |
| 1.6 | `getdisplayinfodata.c` reads capabilities/state from the display's compositor |
| **Acceptance** | identical behaviour on VESA, VMware SVGA, nouveau, hosted X11/SDL; `alphascreen` and `wpaaglobal` pass; screen drag works |

### WP2 - Compositor into gfx.hidd, no Intuition dependency

| # | Task |
|---|---|
| 2.1 | Move `compositor_class.c`/`displaymode.c` to `rom/hidds/gfx/gfx_compositorclass.c`, genmodule class in `gfx.conf` |
| 2.2 | `VideoControl` tags for composition flags and pre-alpha hook; `MrgCop` fills `HIDD_ViewPortData.CompFlags/PreAlphaHook`; compositor reads them instead of `GetAttr(SA_*)`; drop `intuition.library` |
| 2.3 | `aHidd_Compositor_ModePolicy` (`FollowTop` only at this stage) |
| **Acceptance** | compositor builds in ROM for pc-x86_64; no `intuition.library` reference in `gfx.hidd` |

### WP3 - Composited layers (window level)

| # | Task |
|---|---|
| 3.1 | Opaque composited layers: `LAYERCOMPOSITED`, single-ClipRect contract, graphics offset formula, `LA_Composited`; `gb_LayerSurfaceChanged` -> `HIDD_Display_SurfaceStackChanged`; surface nodes in the compositor drawn like alpha screens (opaque fast path: `CopyBox` + subtract from base redraw) |
| 3.2 | Test: `CreateUpfrontLayerTagList` composited layer on a screen, render, move, reorder. Criterion: `MoveLayer` performs zero `BltBitMap` in hyperlayers |
| 3.3 | Occlusion split (`occludeshape`), `LA_Opacity`, `LA_AlphaSurface` (ARGB32 surface, opaque pen rendering), `IsLayerHitable` |
| 3.4 | Intuition tags `WA_Opaqueness`, `WA_AlphaSurface`; `SA_OpacitySupport` etc.; refresh semantics |
| 3.5 | Memory budget per screen with automatic SMART fallback |
| 3.6 | `BltBitMapAlpha()` public API |
| **Acceptance** | translucent window over a repainting window renders correctly; moving it generates no damage below; VESA, VMware, nouveau |

### WP4 - Plane API and hybrid compositor

| # | Task |
|---|---|
| 4.1 | `HIDD_PlaneInfo`/`HIDD_PlaneState`, `GetPlaneInfo`, `CommitPlanes`, `WaitLatch`, `aHidd_Display_PlaneCount/VBlankCount`; base = one primary plane implemented via `Show` |
| 4.2 | Hybrid assignment in the base compositor: flatten requests, assign planes by constraints, blit the rest into `ComposedBitMap`; `RectChanged` no-op for plane-scanned bitmaps |
| 4.3 | `ModePolicy = Native`; generic `DisplayToBMCoords`/`BMToDisplayCoords` from plane state; compositor sets `COMPF_SCALE` |
| 4.4 | Cursor plane preference in `SetCursor*` |
| 4.5 | Hosted SDL plane emulation (textures) for validation |
| **Acceptance** | with the SDL emulation: two screens -> two planes, third screen blitted; drag at native mode with scaling; existing tests unchanged on one-plane drivers |

### WP5 - Driver bring-up

| # | Driver | Task |
|---|---|---|
| 5.1 | vcgfx | planes from HVS generation; `CommitPlanes` authors the display list; retire private overlay attribute; vc4gallium via public API |
| 5.2 | vmwaresvga | planes via DRM atomic; VirtualBox VMSVGA / VMware Workstation testing |
| 5.3 | amdgpu | same KMS path as 5.2; real hardware |
| 5.4 | nouveau | same KMS path; nv50 ovly / wndw planes; real hardware |
| 5.5 | IntelGMA | retire private compositor onto base hybrid (flip/blit) |
| 5.6 | amigavideo | compositor subclass over copper lists; planes `VSPLIT_ONLY`; UAE testing |

---

## 5. Verification

| Test | Covers | Status |
|---|---|---|
| `Tests/graphics/alphascreen` | alpha screen composition, pixel-exact | DONE exists |
| `Tests/graphics/wpaaglobal` | `WritePixelArrayAlpha` global alpha | DONE exists |
| `Tests/benchmarks/graphics/layerops`, `Tests/layers/newlayer` | layers behaviour and performance | DONE exist |
| composited layer test (WP3.2) | surface rendering, zero-blit moves | TODO |
| plane assignment test (WP4) | request->plane mapping, fallback to blit, atomic commit | TODO |
| coordinate test | `COMPF_SCALE` pointer/drag/bounds on a scaled display | TODO |

Targets: VESA (QEMU), VMware SVGA (QEMU/VirtualBox), hosted X11/SDL, nouveau and amdgpu hardware, Raspberry Pi 3/4/5, UAE for amigavideo.

---

## 6. Risks and open questions

* **Memory.** A composited window holds its surface while visible. Budget with fallback (WP3.5) is mandatory before enabling by default.
* **Direct screen-bitmap access.** Programs drawing into `Screen->RastPort` or locking the screen bitmap keep working because the screen bitmap remains the opaque base request. They cannot draw *over* composited layers; document this.
* **Code that walks `Layer.ClipRect`.** Composited layers present one hidden ClipRect, the same view a fully obscured smart window gives today. Audit the few external users (muimaster, asl, gadtools).
* **Plane counts and scaler limits** on HVS (display-list RAM, line-buffer memory, HVS5 2:1 downscale) bound how many requests get planes; the hybrid fallback covers the rest.
* **Lock ordering.** The presenter must never be entered with a layer lock held while the compositor may call back into graphics; the compositor calls only `Hidd_Gfx` blits, which keeps this safe, but it must be stated as a rule.
* **Classic chipset.** Composited layers are refused where the screen bitmap is the scan-out and no planes exist; the design degrades to today's behaviour.
* **Double/triple-buffered surfaces** (MorphOS `LT_AllowDoubleBuffered`) are a follow-on, not part of this plan.

---

## 7. Contributing

Work that is open and self-contained: WP0.7-0.11, WP3.1/3.2 (composited layer contract in layers and graphics), WP3.5 (memory budget), WP4.5 (SDL plane emulation), WP5.2 (vmwaresvga planes).

Rules for contributions in this area:

1. The presenter lives in the compositor, never in layers.library or Intuition.
2. Hardware is reached only through `Hidd_Display` planes; no driver-specific code above the Display.
3. Composited and alpha windows are opt-in; simple/smart/super semantics and memory footprint are unchanged unless asked for.
4. Every change keeps `pc-x86_64` and `linux-x86_64` building and the existing graphics and layers tests passing.

---

## 8. References

* `rom/hidds/gfx/gfx.conf`, `gfx_displayclass.c`, `gfx_display.h`, `include/gfx.h`
* `rom/graphics/graphics_display.c`, `graphics_compositor.c/.h`, `getdisplayinfodata.c`, `scrollvport.c`, `updatebitmap.c`, `gfxfuncsupport.c`
* `workbench/devs/monitors/Compositor/` (software compositor, to be moved)
* `rom/hyperlayers/layers_intern.h`, `basicfuncs.c` (backing surface)
* `arch/arm-native/soc/broadcom/2708/hidd/vcgfx/vcgfx_hvs*.{c,h}` (HVS display lists)
* `workbench/hidds/{vmwaresvga,amdgpu,nouveau}/libdrm/arosdrm.c` (plane/atomic ioctls)
* Commits: `d37d20f52c` (layers backing surface), `8a16cdb769` (nouveau on the system compositor); PR #1639 (`COMPF_SCALE`)
* Design notes: gfx HIDD Display/DMEnum split (2026-06), hyperlayers composition study (2026-09/10), display composition analysis (2026-10-18)
