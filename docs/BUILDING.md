# Building CaesarPad

These are the developer build steps. Players can install the published IPA as
described in the [README](../README.md#get-caesarpad) and the
[installation guide](INSTALL_IPA.md).

## Run in iPad Simulator

You need macOS, Xcode, and your own legally purchased Caesar III files. Then:

```sh
git clone --recurse-submodules https://github.com/chrissotraidis/caesarpad.git
cd caesarpad
C3_SOURCE_DIR="/absolute/path/to/C3" scripts/install.sh
```

`scripts/install.sh` checks the required tools and game-data markers, selects a booted
iPad Simulator (or the first available iPad), builds CaesarPad, installs it, injects the
local data, and launches the app. Set `SIMULATOR_UDID` only when you want a specific
Simulator. On the first launch, confirm Augustus's two local-directory prompts. The game
data is already available under the app's `Documents/C3`.

### Prerequisites and expected game-data layout

- macOS with full Xcode. Xcode 26.6 is the currently verified version
- Xcode opened once, with its license accepted
- an iPad Simulator runtime installed from Xcode Settings → Components
- CMake 3.25 or newer, Git, `curl`, and network access for the first build
- a legally purchased Caesar III data directory containing at least:

```text
C3/
├── c3.eng
├── c3_model.txt
├── c3.sg2
├── c3.555
└── ...
```

The automation currently validates the English `c3.eng` layout. CaesarPad never copies
game data into Git and `ref/` is ignored by the repository.

### Troubleshooting a first build

- **No iPad Simulator found:** install an iOS Simulator runtime in Xcode Settings →
  Components, then retry.
- **Xcode asks for setup:** launch Xcode once, accept its license, and let it install
  additional components.
- **Game data not found:** point `C3_SOURCE_DIR` at the directory that directly contains
  `c3.eng` and `c3_model.txt`.
- **SDL download fails:** check network access and retry. Downloads are version- and
  checksum-pinned, and a mismatched archive is rejected.
- **Source validation fails:** preserve local edits and use a fresh recursive clone.
  See the [source update guide](source-maintenance/README.md). Builds never reset dependencies.
- **Choose another iPad:** run
  `SIMULATOR_UDID="<udid>" C3_SOURCE_DIR="/path/to/C3" scripts/install.sh`.

## Physical iPad

Build and sign locally with your Apple development team:

```sh
DEVELOPMENT_TEAM=ABCDE12345 scripts/build-device.sh
```

For the unsigned public-preview format, run `scripts/build-device.sh` without a team and
then `scripts/package-ios.sh`. See the [IPA installation guide](INSTALL_IPA.md) and
[release checklist](RELEASE_CHECKLIST.md). Broader device-matrix acceptance remains
separate from the completed local iPad build, install, launch, and touch testing.

## How it works

CaesarPad pins a [maintained Augustus fork](https://github.com/chrissotraidis/augustus/tree/caesarpad/maintained)
and a [maintained SDL fork](https://github.com/chrissotraidis/SDL/tree/caesarpad/maintained).
The upstream Augustus base remains `69c69827682a11eaaa400c5a77198131249bfe2a`, and SDL remains
2.32.10. [Exact pins](../sources.lock.json), [patch-to-commit mapping and update instructions](source-maintenance/README.md)
make the source reproducible without patch replay. Existing integration features include:

1. landscape-only iOS presentation
2. long-press and two-finger right-click mappings
3. lifecycle and automation scaffolding
4. background autosave and cold-launch recovery
5. the CaesarPad display name
6. a persistent touch-position cursor and larger iPad UI defaults
7. intent-locked two-finger pan versus pinch zoom
8. a native touch-control guide
9. persistent Apple Pencil and traditional-touch modes
10. a simplified control bar that removes the duplicate native pause button and labels Pencil state
11. compact top-bar controls and safe event-video shutdown during iPad backgrounding
12. the CaesarPad release identity, version, and Files-visible Documents directory
13. responsive game-folder import and reuse of existing app storage

The original 1024×1024 CaesarPad icon lives downstream in `assets/ios/` and is validated
as opaque before each build and is also tracked in the engine. SDL2_mixer 2.8.2 remains
an unmodified, checksum-pinned release, and every extracted file is verified. Source archives
include all nested sources, retained licenses, and an integrity manifest.

Run `scripts/fetch-deps.sh` and then `scripts/check-repo-safety.sh` before committing.

## What the automated suite proves

```sh
scripts/test.sh
```

The suite builds and installs the app, injects local game data, starts a mission, places a
building, pans and zooms the city, exercises every core touch mapping, verifies the in-game pause and
resume, backgrounds the app, checks the recovery save, and proves cold-start restoration. Its
recorded end-to-end runs passed on the earlier verified iPad runtime. The current iOS 26.5
Simulator rotates synthesized pixel-coordinate taps differently, so that legacy mission-flow
test needs recalibration. The touch-engine tests and identifier-based native UI tests pass.
The complete clean-build path passed twice consecutively on the recorded iPad runtime, and
the device build can be packaged as an unsigned IPA with signing and game-data audits.

Simulator automation proves event routing and visible game behavior, while a local
developer-signed build proves physical-iPad install and launch.

Evidence and exact pinned inputs are recorded in [STATE.md](../STATE.md). The complete
implementation and hardware-only boundary are summarized in
[FINAL_REPORT.md](../FINAL_REPORT.md).

## Design, engineering, and research documents

- [Feasibility report](feasibility-report.md)
- [Product overview](prd/00-product-overview.md)
- [Functional requirements](prd/01-functional-requirements.md)
- [Technical requirements](prd/02-technical-requirements.md)
- [UX requirements](prd/03-ux-requirements.md)
- [Engineering roadmap](prd/04-roadmap.md)
- [Autonomous task breakdown](prd/05-task-breakdown.md)
- [Testing plan](prd/06-testing-plan.md)
- [Risk register](prd/07-risk-register.md)
- [Release strategy](prd/08-release-strategy.md)
- [IPA installation guide](INSTALL_IPA.md)
- [Release checklist](RELEASE_CHECKLIST.md)
- [Rights and licensing boundary](../RIGHTS_AND_LICENSES.md)
- [Third-party notices](../THIRD_PARTY_NOTICES.md)
- [Augustus research annex](research/annex-augustus.md)
- [SDL on iOS and port precedents](research/annex-ios-sdl.md)
- [Licensing and legal research](research/annex-licensing.md)
