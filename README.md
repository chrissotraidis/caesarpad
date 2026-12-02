# CaesarPad

<p align="center">
  <img src="assets/ios/AppIcon.png" width="128" height="128" alt="CaesarPad app icon: a Roman arch opening onto a city">
</p>

<p align="center">
  <img alt="iPadOS 15+" src="https://img.shields.io/badge/iPadOS-15%2B-0A84FF?logo=apple">
  <img alt="Powered by Augustus" src="https://img.shields.io/badge/engine-Augustus-8B5A2B">
  <img alt="Developer preview" src="https://img.shields.io/badge/status-developer%20preview-FFD60A">
  <img alt="Caesar III game data not included" src="https://img.shields.io/badge/game%20data-not%20included-FF453A">
  <a href="https://github.com/chrissotraidis/padmint"><img alt="CaesarPad setup in PadMint" src="https://img.shields.io/badge/PadMint-guided%20setup-3EB489"></a>
  <a href="https://discord.gg/xwHfUD2bxW"><img alt="Join the CaesarPad Discord" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

**Caesar III on iPad, powered by the open-source Augustus engine.**
CaesarPad packages [Augustus](https://github.com/Keriew/augustus) as a landscape
iPadOS app. It adds direct touch and Apple Pencil input, readable interface
scaling, visible cursor feedback, map gestures and lifecycle recovery, so a
mission can be started, panned, zoomed, paused and played without a keyboard.

CaesarPad pins a [maintained Augustus fork](https://github.com/chrissotraidis/augustus/tree/caesarpad/maintained)
and a [maintained SDL fork](https://github.com/chrissotraidis/SDL/tree/caesarpad/maintained).
Augustus and its Julius foundation retain their authorship. CaesarPad
contributes the Apple integration and repeatable build and Simulator automation.

> [!IMPORTANT]
> This repository contains the mobile integration and build scripts. It does
> **not** contain Caesar III or any of its game data. You supply your own legally
> purchased files locally.

> [!NOTE]
> **AI disclosure:** CaesarPad uses substantial AI assistance for code, tests,
> documentation, debugging and maintenance. Some support replies and maintenance
> tasks are automated. There is no audited percentage of AI-generated code.
> Build, test and device records describe what was checked. This disclosure
> concerns CaesarPad's workflow, not the authorship of its upstream projects.

![CaesarPad running a developed Roman city on iPad](docs/readme/caesarpad-gameplay.jpg)

## Get CaesarPad

The IPA on the [releases page](https://github.com/chrissotraidis/caesarpad/releases)
contains no game data, so no build is needed. You add your own game files in the
app. [PadMint](https://github.com/chrissotraidis/padmint) lists CaesarPad with
the same steps.

You need an iPad on iPadOS 15 or newer and your own Caesar III, for example from
[GOG](https://www.gog.com/en/game/caesar_3) or
[Steam](https://store.steampowered.com/app/517790/Caesar_3/).

1. Download `CaesarPad-0.1.1-preview.3-unsigned.ipa` from
   [0.1.1 Preview 3](https://github.com/chrissotraidis/caesarpad/releases/tag/v0.1.1-preview.3)
   and check it against its `.sha256` file.
2. Sign and install it with AltStore Classic, SideStore or Sideloadly using your
   own Apple ID. Launch it once so iPadOS creates its Files-visible folder.
3. Put your Caesar III data folder anywhere in Files. It must directly contain
   `c3.eng`, `c3_model.txt`, `c3.sg2` and the rest of the game's data files.
4. In CaesarPad, acknowledge the game-data prompt, select that folder and tap
   **Open**. CaesarPad shows an importing message while it copies the files.

If you already copied the files to **Files → On My iPad → CaesarPad → C3**, select
that exact `C3` folder and CaesarPad uses it in place.

**Updating:** install over the existing app with the same bundle ID, signing
team and entitlements. Don't uninstall first, because uninstalling can remove
the Files-visible Documents container and its saves.

The [installation guide](docs/INSTALL_IPA.md) covers checksums, backups and
signing in detail.

## Current status

CaesarPad **0.1.1 Preview 3** (build 3) is the current release. It shows the
game the right way up and full screen when iPadOS puts it on a TV or monitor as
an extended display. A build of this release was played on an iPad Pro over a
1280×720 TV in November 2026, and the release IPA was installed in place on
that iPad with its data kept.

What works today:

- Augustus runs in landscape on iPad, verified in the Simulator and through a
  local developer-signed build on a physical iPad.
- Direct touches leave a visible 140% cursor at the last touched position, and
  iPad builds use a minimum 150% display scale for larger text and controls.
- Backgrounding creates a recovery save, and a cold launch resumes and consumes
  it.
- The app's Documents folder is Files-visible for game-data setup and save
  backup.
- Engine touch tests and identifier-based iPad UI checks pass on the current
  toolchain.

Not shipped yet:

- physical-iPad sign-off for touch comfort, multitouch feel, audio routes,
  lifecycle stress, performance, thermals, Pencil and trackpad
- broader device and iPadOS-version coverage
- localized recovery UI beyond the existing importer feedback
- an AltStore source, TestFlight or App Store listing

See [screenshots](docs/screenshots.md), [project state](STATE.md) and the
[final report](FINAL_REPORT.md).

## Frequently asked questions

<details>
<summary><strong>How do the touch controls work?</strong></summary>

| Gesture | Action |
|---|---|
| Tap | Move the visible cursor, then select, place, or press an engine UI control |
| One-finger drag | Pan the city map |
| Two-finger drag | Pan the city map. Parallel movement is locked away from zoom |
| Long press | Right-click: cancel the active tool or open information |
| Pinch | Zoom through Augustus's native touch zoom |
| Two-finger tap | Alternate right-click |
| Game speed **pause/play** | Pause or resume from Caesar III's bottom-right panel |
| Top-bar **?** button | Show the control guide and Caesar III interaction model |
| Top-bar **Pencil Off / On** control | Toggle persistent Pencil mode: Pencil selects and places, and fingers only pan or pinch |

Traditional touch remains the default. Pencil mode distinguishes Apple Pencil
at the UIKit input boundary, prevents finger taps from changing the city, and
keeps one-finger map panning and pinch zoom available.

</details>

<details>
<summary><strong>Can I select groups of walkers or units?</strong></summary>

No. Caesar III is a city builder, so walkers are autonomous and can't be
group-selected. Military legions are ordered individually.

</details>

<details>
<summary><strong>Does CaesarPad support game controllers?</strong></summary>

No. Augustus is built without joystick support, so play uses touch, Apple
Pencil and the on-screen controls.

</details>

<details>
<summary><strong>Which Caesar III files work?</strong></summary>

A legally purchased Caesar III data folder that directly contains `c3.eng`,
`c3_model.txt`, `c3.sg2` and `c3.555`. The build automation currently validates
the English `c3.eng` layout.

</details>

<details>
<summary><strong>Will an update keep my saves?</strong></summary>

Yes, when you install over the existing app. The preview uses bundle identifier
`com.chrissotraidis.caesarpad`, and packages with a different identifier are
separate apps that don't share Documents data. Back up the complete app
Documents and settings before changing sideloading tools. A save-only export
isn't a full recovery backup.

</details>

## Report a problem

Report app installation, touch, graphics and crash issues to
[CaesarPad issues](https://github.com/chrissotraidis/caesarpad/issues) with your
iPad model, iPadOS version, the app version and source pins, and the steps that
led to the problem. A report goes upstream only after it has been isolated
against that upstream revision.

Never share or attach Caesar III game files, saves, signing material or private
identifiers.

## Build and contribute

Development uses macOS with full Xcode, an iPad Simulator runtime, CMake 3.25 or
newer, Git and `curl`. With your own Caesar III files, this builds CaesarPad
and launches it in a Simulator:

```sh
git clone --recurse-submodules https://github.com/chrissotraidis/caesarpad.git
cd caesarpad
C3_SOURCE_DIR="/absolute/path/to/C3" scripts/install.sh
```

[Build instructions](docs/BUILDING.md) · [Source maintenance](docs/source-maintenance/README.md) ·
[Release checklist](docs/RELEASE_CHECKLIST.md) · [Project state](STATE.md) ·
[Feasibility report](docs/feasibility-report.md)

## Community and support

[Join the Discord](https://discord.gg/xwHfUD2bxW) for help and news. It is one
community for CaesarPad and its sibling projects, such as KartPad, BlueWake and
MeleePad. Ask about setup and installing, share how it runs on your device, and
hear about new releases first.

Found a bug? [Open an issue](https://github.com/chrissotraidis/caesarpad/issues)
with your device, its OS version and the steps that led to it.

## License

Engine and project code are available under the
[GNU Affero General Public License v3.0](LICENSE). Augustus retains its own
copyright and license notices. See the complete
[rights boundary](RIGHTS_AND_LICENSES.md) and
[third-party notices](THIRD_PARTY_NOTICES.md).

## Legal

CaesarPad contains no Caesar III game data. You must supply your own legally
purchased copy from a source such as [GOG](https://www.gog.com/en/game/caesar_3)
or [Steam](https://store.steampowered.com/app/517790/Caesar_3/).

CaesarPad is not affiliated with or endorsed by the Augustus contributors or the
rights holders of Caesar III. “CaesarPad” is an unofficial descriptive project
name.
