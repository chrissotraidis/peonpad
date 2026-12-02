# PeonPad project overview

<p align="center">
  <img src="assets/peonpad-banner.png" alt="PeonPad — real-time strategy, native on iPad" width="100%">
</p>

PeonPad is an independent Apple-platform Warcraft II port built on the open-source
[Stratagus engine](https://github.com/Wargus/stratagus) and
[Wargus game layer](https://github.com/Wargus/wargus). It runs engine code
directly on iPadOS. It does **not** run a Windows executable, emulate x86, or
stream a game from another computer.

```text
Your legally owned game media
            │
            ▼  extract on desktop with Wargus tooling
    local data.Wargus folder        never tracked by Git
            │
            ▼  copy after installation through Files/Finder
    PeonPad Documents/data.Wargus   private app-container data
            │
            ▼
        your iPad over USB
```

This repository is currently a **developer preview**. A signed build has been
installed and exercised on a physical M2 iPad Pro. The unsigned preview IPA is
data-free and requires user-side signing plus a separately copied `data.Wargus`.
There is no App Store, TestFlight, or in-app content importer yet.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/ipad-skirmish.png" alt="PeonPad running a snowy Warcraft II skirmish on iPad"></td>
    <td width="50%"><img src="assets/screenshots/ipad-battle.png" alt="PeonPad running a large battle on iPad"></td>
  </tr>
  <tr>
    <td align="center"><strong>Touch-ready skirmishes</strong><br><sub>Native UI, fog of war, selection and build commands</sub></td>
    <td align="center"><strong>The full battlefield</strong><br><sub>Large encounters rendered through SDL2 and Metal</sub></td>
  </tr>
</table>

<details>
  <summary><strong>Open the original title-screen capture</strong></summary>
  <br>
  <p align="center"><img src="assets/screenshots/ipad-title.png" alt="A user-supplied Warcraft II title screen displayed by PeonPad on iPad" width="82%"></p>
</details>

<sub>These are user-supplied, in-game captures from a privately built copy using
legally owned game data. They document compatibility. They are not included as
application assets. Warcraft II artwork and marks belong to Blizzard
Entertainment and its licensors. See [asset provenance](assets/README.md).</sub>

## What works today

| Area | State | Evidence |
| --- | :---: | --- |
| Native iPad runtime | ✅ | ARM64 iPadOS binary, SDL2 Metal renderer, landscape safe areas |
| Warcraft II campaigns | ✅ | Original and Beyond the Dark Portal missions launch, render and play |
| Skirmish | ✅ | Classic and Modern modes launch and play |
| Touch input | ✅ | Selection, command chords, camera pan and ten shared control groups |
| Save/load | ✅ | Manual saves, autosaves and relaunch loading exercised on device |
| Text entry | ✅ | iPad software keyboard appears for save names and network fields |
| Repeated menu cycles | ✅ | Quit-to-menu regression exercised across device sessions |
| Complete-match regression | ⏳ | A full start-to-victory match still needs to be recorded |
| Hardware keyboard/mouse | 🧪 | Native SDL paths are retained. Magic Keyboard acceptance is pending |
| Multiplayer | 🧪 | Engine support exists. Local and online play are unverified on iPad |
| Replay playback | ⏸️ | Hidden in the private iPad profile until legacy playback is reliable |
| Files-visible game data | ✅ | Loads validated `Documents/data.Wargus` copied after installation |
| Error messages and launch log | ✅ | Engine errors show a **PeonPad stopped** message. Each launch writes `PeonPad.log`. Data from Wargus 3.1 or older is turned away at launch |
| In-app folder picker | 🧭 | Planned. The previews use the Files-visible app folder |

The private Warcraft II profile exposes original campaigns plus Skirmish
Classic and Skirmish Modern. Incompatible legacy custom modes are deliberately
excluded instead of being presented as working. See
[the iPad test notes](ipad-test-notes.md) for the regression matrix and the
reasoning behind each product decision.

## Project boundary

The separation between code and content is a feature, not a packaging detail.

### This repository contains

- GPL-licensed Stratagus/Wargus source at revision-locked snapshots
- PeonPad's Apple-platform integration, touch controls and build tooling
- Vendored open-source dependencies and their notices
- Original PeonPad icon, launch artwork and README banner
- Documentation screenshots supplied by the device owner

### This repository does not contain

- Blizzard game executables, installers, MPQs, discs or extracted game data
- Warcraft II art, audio, video or maps as application resources
- A redistributable free-content bundle. Aleona's Tales remains audit-blocked
- Signing identities, provisioning profiles, saves, logs or account secrets

Before every distributable build, PeonPad scans the application bundle for
forbidden proprietary inputs. The repository ignore rules independently block
the same classes of local files. See [`NOTICE`](../NOTICE),
[`LICENSES/README.md`](../LICENSES/README.md), and
[the Aleona asset audit](aleona-asset-audit.md).

## Architecture

| Layer | Role |
| --- | --- |
| **Stratagus** | Native RTS simulation, renderer and input loop |
| **Wargus** | Warcraft II-compatible scripts and desktop data tooling |
| **SDL2** | UIKit windowing, events, audio and Metal-backed rendering |
| **PeonPad Apple layer** | Safe areas, Retina coordinates, lifecycle, touch chords and text input |
| **Xcode** | Native iPadOS compilation, Personal Team signing and USB deployment |

The target is currently `TARGETED_DEVICE_FAMILY=2`: **iPad only**. An iPhone is
also ARM64, but PeonPad has not adapted or accepted its UI, safe areas, touch
density, performance or thermal behavior. iPhone support should not be claimed
until those product and device tests exist.

A physical iPhone 14 bring-up confirmed that the arm64 app can install and
launch, while also exposing the expected layout and multitouch gaps. See
[the iPhone bring-up notes](iphone-bringup-notes.md) for the findings, likely
input-transform issue, proposed adaptation stages and acceptance gates.

## What GPL-2.0 means

GPL-2.0 is the open-source license for PeonPad's code. In practical terms:

- You may run, study and modify PeonPad for private use.
- You may share PeonPad, including modified versions and commercial builds.
- If you distribute a PeonPad binary or modified version, you must make the
  corresponding source available under GPL-2.0 and preserve the license and
  copyright notices.
- The software is provided without a warranty.

Those permissions apply to PeonPad's GPL-covered source, not to Warcraft II game
data, artwork, audio, video or trademarks. GPL-2.0 cannot grant rights that the
PeonPad project does not own. Read the complete terms in [`LICENSE`](../LICENSE).
The [GNU GPL-2.0 page](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html)
also provides the canonical license text and supporting material. This summary
is explanatory, not legal advice.

## Roadmap

- [x] Reproducible native Apple Silicon macOS baseline
- [x] Physical-device iPadOS ARM64 build through SDL2 and Metal
- [x] Campaigns, skirmishes, touch commands, camera pan and software keyboard
- [x] Save/load and repeated quit-to-menu device checks
- [x] Build an audited, data-free unsigned IPA from public source
- [x] Load validated `data.Wargus` from the Files-visible app folder
- [ ] Complete and record a full match regression
- [ ] Add an in-app Files picker and validation for owned `data.Wargus`
- [ ] Ship discoverable Shift/Control/Alt touch modifiers
- [ ] Accept Magic Keyboard, mouse and trackpad combinations on hardware
- [ ] Test local and online multiplayer on iPad
- [ ] Repair or replace replay playback
- [x] Validate the public installer route from an unrelated clean clone
- [ ] Find a redistribution-cleared libre content path
