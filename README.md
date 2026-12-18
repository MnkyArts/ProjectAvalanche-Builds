# Project Avalanche builds

The storage behind the Project Avalanche launcher's updates (version 0.5 and later). Nothing here is meant to be
downloaded by hand: get the game from the releases of
[MnkyArts/ProjectAvalanche](https://github.com/MnkyArts/ProjectAvalanche/releases).

- **Releases `build-<n>`**: one per build, every file and patch named by its SHA-256, plus the two build lists.
  Published releases are immutable.
- **`v1/`**: what the launchers ask for, signed: the key list and one pointer per channel and system. GitHub Pages
  serves it as the second of the launcher's two addresses.
- **`record/`**: every key list, pointer and build list ever published.
- **`publisher.json`**: the root keys, the download addresses and the source repository.

A file here is believed for its signature, never for lying here: a key list counts by one of the two root keys built
into the launcher, a pointer by the key list, a build list and every file by the hashes the pointer names. Written by
the source repository's workflows and the maintainer's signing.
