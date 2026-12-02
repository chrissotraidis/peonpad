# PeonPad

<p align="center">
  <img src="platform/apple/ios/PeonPadAssets.xcassets/AppIcon.appiconset/PeonPadIcon.png" width="128" height="128" alt="PeonPad app icon: two orc engineers working over a giant strategy tablet">
</p>

<p align="center">
  <img alt="iPadOS 16+" src="https://img.shields.io/badge/iPadOS-16%2B-0A84FF?logo=apple">
  <img alt="SDL2 on Metal" src="https://img.shields.io/badge/renderer-SDL2%20on%20Metal-5E5CE6">
  <img alt="Stratagus and Wargus source port" src="https://img.shields.io/badge/engine-Stratagus%20%2B%20Wargus-FF9F0A">
  <img alt="Developer preview" src="https://img.shields.io/badge/status-developer%20preview-FFD60A">
  <img alt="Game data not included" src="https://img.shields.io/badge/game%20data-not%20included-FF453A">
  <a href="https://github.com/chrissotraidis/padmint"><img alt="PeonPad setup in PadMint" src="https://img.shields.io/badge/PadMint-guided%20setup-3EB489"></a>
  <a href="https://discord.gg/xwHfUD2bxW"><img alt="Join the PeonPad Discord" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

**Warcraft II on iPad as a native ARM64 app, built on the Stratagus engine and the Wargus game layer.**
PeonPad renders through SDL2 and Metal, maps classic RTS actions to touch
gestures and adds an on-screen bank of ten control groups. The original
campaigns, Beyond the Dark Portal and Skirmish play on iPad, with saves and the
software keyboard.

PeonPad is an independent Apple-platform port built on the open-source
[Stratagus engine](https://github.com/Wargus/stratagus) and
[Wargus game layer](https://github.com/Wargus/wargus). It runs the engine code
directly on iPadOS. PeonPad adds safe areas, Retina coordinates, lifecycle
handling, touch chords, text input and the build tooling. See the
[project overview](docs/project-overview.md) for the architecture and the
code/content boundary.

> [!IMPORTANT]
> **PeonPad does not include Warcraft II.** To play, you provide data extracted
> from your own legally owned copy on a Mac or PC. That game content stays local
> to your machine and is never part of the PeonPad download.

> [!NOTE]
> **AI disclosure:** PeonPad uses substantial AI assistance for code, tests,
> documentation, debugging and maintenance. Some support replies and maintenance
> tasks are automated. There is no audited percentage of AI-generated code.
> Build, test and device records describe what was checked. This disclosure
> concerns PeonPad's workflow, not the authorship of its upstream projects.

<p align="center">
  <img src="docs/assets/screenshots/ipad-touch-demo.gif" alt="PeonPad running Warcraft II with touch controls on iPad" width="640">
</p>

## Get PeonPad

The IPA on the [releases page](https://github.com/chrissotraidis/peonpad/releases)
contains no game data, so no build is needed. You copy your own extracted game
data into the app's folder. [PadMint](https://github.com/chrissotraidis/padmint)
lists PeonPad with the same steps.

You need an iPad on iPadOS 16 or newer and a complete `data.Wargus` folder,
extracted on a computer from your own Warcraft II with **Wargus 3.2 or newer**
(PeonPad is tested with 3.3.x). Use the
[Wargus extraction guidance](https://github.com/Wargus/wargus#extracting-data-for-macos),
or PeonPad's own `scripts/prepare-ipad-build.sh` described in the
[build instructions](docs/BUILDING.md). PeonPad turns away data made by Wargus
3.1 or older.

1. Download `PeonPad-0.1.1-preview.4-unsigned.ipa` from
   [0.1.1 Preview 4](https://github.com/chrissotraidis/peonpad/releases/tag/v0.1.1-preview.4)
   and check it against its `.sha256` file.
2. Sign and install it with AltStore Classic, SideStore or Sideloadly, signed
   with your own Apple ID.
3. Open PeonPad once. With no data present, it shows the expected Files location
   and closes.
4. In Files or Finder file sharing, copy the complete folder to
   `On My iPad/PeonPad/data.Wargus`, then open PeonPad again.

PeonPad checks `scripts/stratagus.lua`, the extraction marker, graphics, maps
and sounds at launch. Don't copy the original installer, `.bin`, MPQ, disc image
or any signing file into the PeonPad folder. Extraction stays on the computer.

**Updating:** install over the earlier preview with the same signing identity to
keep `data.Wargus`, saves and preferences.

The [installation guide](docs/INSTALL_IPA.md) has the full requirements, the
LiveContainer folder and what the release audit checks.

## Current status

PeonPad **0.1.1 Preview 4** (build 8) is the current release. It shows the game
the right way up and full screen when iPadOS puts it on a TV or monitor as an
extended display. A build of this release was played on an iPad Pro over a
1280×720 TV in November 2026, and the release IPA was installed in place on
that iPad with `data.Wargus` and preferences kept.

A signed build has been installed and exercised on a physical M2 iPad Pro on
iPadOS 26.5.2. Other iPad hardware still needs testing. PeonPad is iPad only.
A physical iPhone 14 bring-up installed and launched the app but exposed layout
and multitouch gaps ([iPhone notes](docs/iphone-bringup-notes.md)).

| Area | State |
| --- | --- |
| Campaigns | Original and Beyond the Dark Portal missions launch, render and play |
| Skirmish | Classic and Modern modes launch and play |
| Touch input | Selection, command chords, camera pan and ten shared control groups |
| Save/load | Manual saves, autosaves and relaunch loading exercised on device |
| Text entry | iPad software keyboard appears for save names and network fields |
| Game data | Loads validated `Documents/data.Wargus` copied after installation |
| Errors | Engine errors show a **PeonPad stopped** message, and each launch writes `PeonPad.log` |
| Still open | A recorded full match, Magic Keyboard and mouse acceptance, multiplayer on iPad and an in-app folder picker |
| Hidden | Replay playback, until legacy playback is reliable |

Incompatible legacy custom modes are deliberately excluded. See the
[iPad test notes](docs/ipad-test-notes.md), the
[engineering log](docs/build-status.md) and the
[roadmap](docs/project-overview.md#roadmap).

## Frequently asked questions

<details>
<summary><strong>How do the touch controls work?</strong></summary>

Ordinary taps stay immediate, and PeonPad adds only the gestures a mouse-first
RTS needs on glass.

| Gesture | Action |
| --- | --- |
| **One finger** | Point, select, drag-select and activate UI |
| **Tap empty terrain** | Clear the current selection |
| **Two-finger tap** | Right-click command at the **leftmost finger** |
| **Three-finger drag** | Pan the battlefield with a modest 1.35× gain |
| **Control group 1–0** | Hold to assign, tap to select, double-tap to select and center |
| **Hardware pointer/keyboard** | Native SDL input, including modifier keys |

Two-finger movement beyond a small tolerance cancels the command. Adding the
third finger cancels that pending command before camera panning begins. The
gestures are gameplay-only, so menus keep normal iPad behavior.

The compact two-row control-group bank sits in the unused lower-left gameplay
rail. Hold a number for half a second to assign the current selection. Assigned
groups turn gold and use the same `1` through `0` slots as a hardware keyboard.

</details>

<details>
<summary><strong>Can I pinch to zoom?</strong></summary>

No. The classic Wargus view is fixed-scale. A visible Shift/Control/Alt modifier
dock is designed but not yet implemented.

</details>

<details>
<summary><strong>Does PeonPad run the Windows game or emulate a PC?</strong></summary>

No. PeonPad runs Stratagus as native ARM64 code on iPadOS and reads your
extracted `data.Wargus`. It doesn't run a Windows executable, emulate x86 or
stream a game from another computer.

</details>

<details>
<summary><strong>Which Warcraft II copies work?</strong></summary>

Any legally owned copy that Wargus 3.2 or newer can extract. The automated
installer route in PeonPad's build script is pinned to the English GOG
Warcraft II Battle.net Edition 2.02 v5 (build 78104) and rejects other editions.
If your FFmpeg has no `libtheora` encoder, Wargus leaves the cinematics out,
and the game still runs without them.

</details>

<details>
<summary><strong>Does multiplayer work?</strong></summary>

Engine support exists, but local and online play haven't been tested on iPad.

</details>

## Report a problem

When the engine hits an error, such as a missing or unreadable file in
`data.Wargus`, PeonPad shows a **PeonPad stopped** message with the reason
before it closes. Every launch is written to `PeonPad.log` in the PeonPad
folder, and the launch before it is kept as `PeonPad.previous.log`. The log
holds the app version, device model, iPadOS version and the engine's messages,
and no game data.

[Open an issue](https://github.com/chrissotraidis/peonpad/issues) with your iPad
model, iPadOS version, the PeonPad version, the steps that led to the problem and
`PeonPad.log` attached. Never upload `data.Wargus`, installers, MPQs, disc
images, saves, provisioning profiles or signing credentials.

## Build and contribute

Development uses an Apple Silicon Mac with full Xcode, Homebrew, CMake 3.27 or
newer, Git and `pkg-config`. Keep changes narrow, preserve the code/content
boundary, and run the usual gate:

```sh
./scripts/preflight.sh
./scripts/build-macos.sh
./scripts/smoke-macos.sh
```

iPad changes also need an actual device pass. Record new device evidence in
[build status](docs/build-status.md) and the
[iPad test notes](docs/ipad-test-notes.md).

[Build instructions](docs/BUILDING.md) · [Project overview](docs/project-overview.md) ·
[Release checklist](docs/RELEASE_CHECKLIST.md) · [Build plan](docs/warcraft2-ipados-build-plan.md)

## Community and support

[Join the Discord](https://discord.gg/xwHfUD2bxW) for help and news. It is one
community for PeonPad and its sibling projects, such as KartPad, BlueWake and
MeleePad. Ask about setup and installing, share how it runs on your device, and
hear about new releases first.

Found a bug? [Open an issue](https://github.com/chrissotraidis/peonpad/issues)
with your device, its OS version and the steps that led to it.

## License

PeonPad source code is distributed under [GPL-2.0](LICENSE). Dependency and
asset notices live under [`LICENSES/`](LICENSES/). The generated PeonPad banner
and project artwork are original, independent branding. Documentation
screenshots are not game assets and are not offered under PeonPad's source-code
license. The game imagery visible inside them remains the property of its
respective rights holders. See [what GPL-2.0 means](docs/project-overview.md#what-gpl-20-means)
for a plain-language summary.

## Legal

Warcraft, Warcraft II, Battle.net, and Blizzard Entertainment are trademarks
or registered trademarks of Blizzard Entertainment, Inc. All associated game
content belongs to its respective rights holders. PeonPad is not affiliated
with, endorsed by, or sponsored by Blizzard Entertainment. You are responsible
for using your game data in accordance with the license for your copy and the
laws that apply to you.
