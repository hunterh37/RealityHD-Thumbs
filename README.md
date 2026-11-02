# RealityHD-Thumbs

JPEG previews for RealityHD props (`assets/<id>.jpg`, 640x480) and scenes (`scenes/<id>.jpg`).

Apps add this repo as a git submodule. The RealityHD Swift package does not depend on it.

Generate: `swift run -q realityhd thumbs <id> --out <dir>`, then convert to jpg.
