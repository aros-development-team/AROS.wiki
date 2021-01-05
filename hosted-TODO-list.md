- Fix the hosted interfacing (see the related [Project page](https://github.com/aros-development-team/AROS/projects/6))
- Separate code compiled for the "host" side, from code compiled for the "AROS" side, so that they do not touch headers or structures defined on the other side. Provide suitable API for passing the necessary information between each part and combine the binaries at link time.

