# Building PeonPad

These are the developer build steps. Players can install the published IPA as
described in the [README](../README.md#get-peonpad) and the
[installation guide](INSTALL_IPA.md).

## What you need

- An Apple Silicon Mac with full Xcode installed and first-launch setup complete
- Homebrew, CMake 3.27 or newer, Git and `pkg-config`
- An iPad running iPadOS 16 or newer, a USB cable and Developer Mode
- An Apple ID available to Xcode for a Personal Team development signature
- A legally owned Warcraft II installation or an extracted `data.Wargus`

The accepted device is an M2 iPad Pro on iPadOS 26.5.2. The deployment target
is iPadOS 16.0. Other iPad hardware still requires testing.

Install the public build dependencies once:

```sh
brew install cmake pkg-config
```

The raw-installer route also needs:

```sh
brew install innoextract ffmpeg
```

PeonPad checks for these tools but never installs or upgrades packages for you.
If the installed FFmpeg lacks its optional `libtheora` encoder, PeonPad
automatically builds a small host-only fallback from the Xiph sources already
vendored by Stratagus. Music conversion still uses the installed FFmpeg. This
avoids requiring a second, expanded FFmpeg package solely for cinematics.

## 1. Clone PeonPad

```sh
git clone https://github.com/chrissotraidis/peonpad.git
cd peonpad
./scripts/preflight.sh
```

The public preflight checks the tracked source snapshots, ignore rules, Xcode,
the iPhoneOS SDK and both compiler probes. It does not require the private
maintainer fixture.

## 2. Prepare the Xcode project

Choose one route. The command builds the host tools, prepares and stages your
game data, and generates `build/ios-xcode/stratagus.xcodeproj`.

**From the validated English GOG installer**

Keep these two original files together in the same directory:

```text
setup_warcraft_ii_2.02_v5_(78104).exe
setup_warcraft_ii_2.02_v5_(78104)-1.bin
```

Then run:

```sh
./scripts/prepare-ipad-build.sh --installer \
  "$HOME/Downloads/setup_warcraft_ii_2.02_v5_(78104).exe"
```

This automated route is pinned to Warcraft II Battle.net Edition 2.02 v5,
English, GOG build 78104. PeonPad verifies both files by SHA-256 before running
`innoextract`, then converts the data with the `wartool` built from this repo.
Other editions are deliberately rejected rather than guessed at. The command
also verifies all 13 cinematics and 19 music tracks before staging the result,
so an unavailable codec cannot silently produce an incomplete iPad build.

**From an existing `data.Wargus`**

If Wargus has already extracted your legally owned game, run:

```sh
./scripts/prepare-ipad-build.sh --data "/path/to/data.Wargus"
```

For unsupported installers, use the extraction guidance in the
[Wargus README](https://github.com/Wargus/wargus#extracting-data-for-macos),
then use this `--data` route. Use Wargus 3.2 or newer: data from Wargus 3.1 or
older calls engine functions PeonPad's Stratagus no longer has, and PeonPad
turns it away at launch. PeonPad validates the expected scripts, extraction
marker, graphics, maps and sounds before staging anything.

> [!WARNING]
> Do not copy the original `.exe`, `.bin`, `INSTALL.MPQ`, disc image, or store
> installer into the app bundle. Those files are desktop extraction inputs.
> The iPad does not execute them.

Both routes leave proprietary content only in ignored local directories. The
staging step removes the redundant installer MPQ and incompatible custom modes
without changing the source data.

## 3. Sign and deploy over USB

1. Connect and unlock the iPad, tap **Trust**, and enable Developer Mode if
   iPadOS requests it.
2. Confirm the device appears in `xcrun devicectl list devices`.
3. In **Xcode → Settings → Accounts**, add your Apple ID. Credentials remain in
   Xcode. PeonPad never receives them.
4. Open `build/ios-xcode/stratagus.xcodeproj`.
5. Select the `stratagus` target, choose your Personal Team under **Signing &
   Capabilities**, and use a unique bundle identifier if Xcode requests one.
6. Select the connected iPad and press **Run**.

The result runs directly on the iPad. The Mac is needed to compile and sign the
developer build, not to stream or host gameplay.

> [!TIP]
> This is a source build with CMake, Xcode signing and user-owned game data.
> If that toolchain is unfamiliar, using Codex from the cloned repository is
> recommended: ask it to follow these build instructions and diagnose any
> preflight or Xcode error. Keep your installer and `data.Wargus` local. They
> should never be uploaded, committed or pasted into a task.

## Manual command breakdown

```sh
./scripts/preflight.sh
./scripts/build-macos.sh
PEONPAD_WC2_DATA_DIR="/path/to/data.Wargus" \
  ./scripts/stage-ios-wc2-test-data.sh
./scripts/generate-ios-xcode.sh --local-data build/ios-wc2-data
open build/ios-xcode/stratagus.xcodeproj
```

The explicit `--local-data` mode is private development only. The one-command
preparation script runs this same sequence and adds installer extraction when
`--installer` is selected.

## Fast macOS development loop

```sh
./scripts/build-macos.sh
./scripts/smoke-macos.sh
./scripts/run-macos.sh --profile wc2 -- -W
```

These defaults use ignored root-level `data.Wargus`. Pass `--data PATH` to the
runtime command, or `PEONPAD_WC2_DATA_DIR=PATH` to the smoke command, when your
extracted folder lives elsewhere. Runtime state stays under ignored `runtime/`.

## Maintainer reference verification

```sh
./scripts/preflight.sh --maintainer
./scripts/build-macos.sh --maintainer
./tests/script-guardrails.sh --maintainer
```

This optional mode verifies the private, immutable `ref/` evidence fixture from
the original port. Normal users do not need or have that fixture and should not
create it.

## Contribution checks

Keep changes narrow, preserve the code/content boundary, and re-run the checks
that cover the surface you touched. The usual gate is:

```sh
./scripts/preflight.sh
./scripts/build-macos.sh
./scripts/smoke-macos.sh
```

iPad changes also require an actual device pass. Simulator or compiler success
is not enough. Start with [build status](build-status.md) and the
[iPad test notes](ipad-test-notes.md), then record new device evidence rather
than replacing it with assumptions.
