# Stage Ambient Player — releases

Published firmware and desktop app of the Stage Ambient Player.

- `manifest.json` lists the newest app for every platform and the newest firmware for every board, with size and
  SHA-256. The desktop app reads it to offer updates; it downloads nothing without the user's consent.
- The files are attached to the [releases](https://github.com/holowieszek/sap-releases/releases):
  `fw-<version>` (firmware image, installed from the app: Device → Device firmware) and `app-<version>`
  (Linux `tar.gz`, Windows `zip`).

Releases are made with the scripts in `tools/release/` of the (private) source repository.
