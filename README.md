# Ancient Wake Releases

Public distribution repository for Ancient Wake game installers, game assets and launcher manifests. The game's Unity source remains private and is not stored here.

## Release policy

- Pull requests for implementation target `staging`.
- A validated deployment promotes `staging` to `main`.
- Only releases built from the promoted `main` commit are available to the public launcher.
- Every manifest records the source commit, version, byte size and SHA-256 for each downloaded file.

There are no game releases here yet. The initial public release will be added after the launcher is connected to GitHub Releases and the current Main build is packaged.