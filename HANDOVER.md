# Advantage360 Pro: Studio and custom editor handover

Updated: 5 November 2026, Asia/Tokyo.

## Objective and user preferences

Help the user manage their Kinesis Advantage360 Pro independently through a visual editor, preserving their custom layout, macros, tap-and-hold actions, and combos. Bluetooth troubleshooting remains an outstanding objective.

The user initially chose to try ZMK Studio, then expressed strong interest in forking and improving Nick Coutsos's Keymap Editor. Both paths have been investigated. No final choice to abandon either path has been made.

**Ask the user before flashing either keyboard half. No flashing has been approved or performed.**

- Explain changes plainly and guide the user one physical step at a time.
- Do not replace the custom layout with factory firmware.
- Do not erase settings or Bluetooth pairings without explaining the consequences and obtaining permission.
- Preserve existing macros and custom behavior definitions.
- The user explicitly authorized inspecting Studio in their Chrome using computer use; that inspection is complete.
- Do not select unrelated serial devices to try to connect Studio.
- Preparing configuration changes and firmware builds was authorized. Creating or flashing additional changes is not automatic approval to install them on the keyboard.

## Confirmed connection behavior

| Test | Result |
| --- | --- |
| Mac USB through CalDigit TS3 dock | Typing works |
| Mac Bluetooth | User reports it does not work |
| Windows USB through a USB hub | User confirmed typing works |
| Windows Bluetooth | Keyboard appears, but pairing fails |
| Existing email macro | User confirmed bottom-right outermost key held with A produces their saved email |

Direct-to-laptop Windows USB was suggested but was not confirmed tested. Do not describe that as a completed test.

An earlier chat, titled **Fix Bluetooth pairing**, recorded an AMD USB controller warning in Windows Device Manager. Its exact error code and relationship to the keyboard were never established. Since Windows USB typing now works through a hub, do not assume the USB controller warning is the cause of Bluetooth pairing failure.

## Chrome / Studio inspection

Inspected the user's Google Chrome at [zmk.studio](https://zmk.studio/) using `mcp__cua_repl`.

1. Studio displayed its welcome screen and USB button.
2. Clicking USB opened Chrome's serial-port chooser.
3. **Adv360 Pro was absent.** Only unrelated serial ports were listed.
4. The chooser was cancelled without selecting or connecting any device.
5. Studio showed a cancellation message, which was dismissed. Chrome was left at the Studio welcome screen.

A read-only macOS USB inspection independently showed an **Adv360 Pro** device from **Kinesis Corporation**, while `/dev/cu.*` showed no corresponding USB serial port.

**Finding:** The keyboard is recognized for USB typing but is not exposing the serial interface Studio needs. The likely explanation is that the installed firmware is a non-Studio build. This is separate from unlocking Studio: an unlock shortcut cannot make a missing USB serial interface appear.

The installed firmware's exact version has not been read. The successful email-macro test supports a match with the repository, but does not prove every installed assignment matches it.

## Repository and local state

- Workspace: `/Users/ali/github/Adv360-Pro-ZMK`
- Repository: <https://github.com/ali-aljufairi/Adv360-Pro-ZMK>
- Local branch: `V3.0`
- Local HEAD: `6abd6d9956a9bb3c950888f0e85fdabced73514f`
- At handover, `config/adv360.keymap` has an uncommitted 10-line addition described below.
- This handover is also a new local file. It has not been uploaded to GitHub.
- A separate remote branch contains the prepared Studio change. The local checkout has **not** been switched to it or updated to its commit.
- The existing remote `V3.0` branch was not changed by this work.

### Configuration files

- `config/adv360.keymap`: actual custom keymap used by both halves.
- `config/adv360_left.keymap` and `config/adv360_right.keymap`: include the shared keymap.
- `config/macros.dtsi`: custom macro definitions included by the shared keymap.
- `config/boards/arm/adv360/macros.dtsi`: another existing macro file; unchanged.
- `config/keymap.json`: an older/different saved layout; **does not match the actual keymap**. Do not treat it as authoritative or regenerate the firmware keymap from it.
- `config/info.json` and `assets/key-positions.png`: physical layout metadata and key-position reference.
- `config/boards/arm/adv360/adv360-layouts.dtsi`: Studio physical-layout definition.
- `config/west.yml`: uses `ReFil/zmk`, revision `adv360-z3.5-2`.
- `.github/workflows/build.yml`: already builds both `firmware-no-clique` and `firmware-clique` artifacts.

### Existing layers in the firmware source

| Index | Node | Access / purpose |
| --- | --- | --- |
| 0 | `default_layer` | Normal typing |
| 1 | `keypad` | Bottom-left outermost key holds this layer; top key immediately left of 6 enables it from the base layer |
| 2 | `mod` | Bluetooth profile selection, clear current pairing, bootloader, version and lighting controls; no existing key activates it |
| 3 | `macro` | Bottom-right outermost key holds this layer from the base layer; includes email/name and media actions |

**Important:** The lack of access to layer 2 explains why standard Mod shortcuts cannot be assumed to work. It is not yet proof of the cause of Bluetooth pairing failures.

An earlier proposal was to repurpose the top key immediately left of 6 as Mod. The user did not approve that placement, and it was **not implemented**. Plan to let the user choose layer access in Studio or the custom editor.

## Prepared Studio change

Remote branch: [`aljufairi/zmk-studio`](https://github.com/ali-aljufairi/Adv360-Pro-ZMK/tree/aljufairi/zmk-studio)

Commit: [`fd4b7f621109c7a44026855a703b469d522f6cff`](https://github.com/ali-aljufairi/Adv360-Pro-ZMK/commit/fd4b7f621109c7a44026855a703b469d522f6cff)

Commit message: `feat(studio): add unlock key combination`

Only `config/adv360.keymap` changed, with this addition inside its `combos` node:

```dts
#if defined(CONFIG_ZMK_STUDIO)
        // Unlock Studio without replacing any existing key assignments.
        combo_studio_unlock {
            bindings = <&studio_unlock>;
            key-positions = <46 59>;
            timeout-ms = <50>;
            layers = <0>;
        };
#endif
```

Proposed interaction: press the **left and right Shift keys together** while on the base layer to unlock Studio. The two presses must be within 50 ms. This adds a new combination; individual key assignments are preserved. The combination has not yet been tested on hardware.

The guard excludes this addition from non-Studio builds, including the right-half build in the existing workflow.

### Completed validation

- Verified all four layers still contain 76 assignments each: **304 existing assignments unchanged**.
- Verified that removing the new conditional block reproduces the original shared keymap exactly.
- Existing macros, tap-and-hold definition, and two existing combos are unchanged.
- Both existing macro files are unchanged.
- `git diff --check` passed.
- GitHub comparison confirmed one changed file, 10 additions, zero deletions.
- The firmware fork provides `&studio_unlock`, the Studio USB snippet, and Studio configuration options.
- Existing left-side workflow enables Studio with `-S studio-rpc-usb-uart` and `-DCONFIG_ZMK_STUDIO=y`.

### Build results and artifacts

[GitHub Actions run 41888900340](https://github.com/ali-aljufairi/Adv360-Pro-ZMK/actions/runs/41888900340) completed with **success**, rechecked when writing this handover.

Both left and right firmware compilation succeeded in each build job.

| Artifact | Purpose | ID | ZIP SHA-256 reported by GitHub |
| --- | --- | --- | --- |
| `firmware-clique` | Studio-enabled matched firmware pair; the artifact name says Clique because Studio and Clique use the same firmware support | `13352338927` | `34e4d39755aa9a7333039bbb15dc8780d86b264cc66a4af57c080aa85d9cc4e6` |
| `firmware-no-clique` | Non-Studio matched firmware pair, built from the same source with the unlock addition excluded | `13353156420` | `4af4852253d6af763b5531cb06b4066030b0ca139288595053d8aaaa965c8266` |

Artifacts were not expired when checked. GitHub reports expiration on 2 February 2027; recheck availability before use.

The Studio artifact was fetched through the GitHub connector, which returned a temporary download reference. **No firmware ZIP or extracted UF2 files were saved to this local workspace, and their binary contents were not independently inspected.** Use the Actions run to retrieve fresh files; do not depend on an old signed download URL.

The non-Studio artifact is a rebuild with the original layout, not a binary backup of the exact firmware currently installed on the keyboard.

## Studio next steps, if the user chooses this path

1. Reconfirm that the user wants to continue with Studio rather than prioritize the editor fork.
2. Download and inspect the `firmware-clique` artifact, identify the matched left and right UF2 files, and retain the non-Studio alternative.
3. Review the only added behavior: both Shift keys together unlock Studio on layer 0.
4. **Ask for explicit permission before entering the flashing procedure.** No approval has been given yet.
5. After approval, walk through one keyboard half at a time. Existing bootloader shortcuts live on the unreachable Mod layer, so physical bootloader buttons may be needed.
6. Use the official [Kinesis firmware instructions](https://kinesis-ergo.com/wp-content/uploads/Advantage360-Professional-Firmware-Update-Instructions-9.5.24-KB360-PRO.pdf) for the physical procedure and button diagram. Do not mix up left and right files. Do not perform a settings reset as a routine prerequisite.
7. Once both halves are updated, verify normal typing, custom email/name macros, tap-and-hold actions, existing combos, and communication between halves.
8. Open Studio in Chrome, confirm Adv360 Pro now appears, connect, then test the unlock combination.
9. Let the user choose how to reach Bluetooth layer 2. Review any mapping before saving.
10. Investigate Bluetooth pairing with the now-accessible profile controls. Confirm the selected profile before clearing any pairing.

### Studio limits already explained to the user

[Official Studio documentation](https://zmk.dev/docs/features/studio) says Studio can assign predefined and compiled custom behaviors, but defining new custom behaviors, changing advanced behavior properties/macros, and configuring combos are not currently provided as general runtime editing features.

Studio saves edits on the keyboard; it does **not** update the GitHub keymap. Saved runtime layouts can override later `.keymap` changes until the user restores stock settings through Studio. Do not casually restore stock settings and lose a runtime layout. Establish which source will be authoritative before mixing file edits and Studio edits.

## Alternative: maintain a custom visual editor

The user repeatedly asked why we should not fork and enhance the editor they already depend on. Treat this as a serious desired direction, rather than steering them back to Studio without addressing it.

Original editor: <https://github.com/nickcoutsos/keymap-editor>

Hosted editor: <https://nickcoutsos.github.io/keymap-editor/>

**No editor fork, local clone, prototype, or editor implementation has been created yet.** Only source/license inspection has been completed. The `aljufairi/zmk-studio` branch above belongs to the keyboard firmware repository, not to a fork of the editor.

### Verified feasibility and caveats

- The [LICENSE](https://github.com/nickcoutsos/keymap-editor/blob/main/LICENSE) is MIT and permits modification/distribution while retaining its notices. Preserve upstream attribution. The top-level `package.json` has a differing `license` field (`ISC`), so reconcile package metadata with the license file before distributing a derivative.
- The [maintainer explicitly states](https://github.com/nickcoutsos/keymap-editor/wiki/Source-Code-Updates) that the public source is older than the deployed app. Do not promise an exact copy of today's hosted editor.
- The [shutdown announcement](https://github.com/nickcoutsos/keymap-editor/wiki/Discontinuing-GitHub-Integration) concerns GitHub integration/backend hosting; Clipboard and Chromium File System editing are intended to continue.
- Available source uses a React 18 / Create React App frontend and a Node/Express backend. Its dependencies need review before relying on or exposing a hosted service.
- The repository contains [local-running instructions](https://github.com/nickcoutsos/keymap-editor/blob/main/running-locally.md) and [the old README](https://github.com/nickcoutsos/keymap-editor/blob/main/old-readme.md).
- Compatibility with this user's includes, conditional preprocessing, custom macros, hold-tap behavior, and modern ZMK syntax has **not** been tested.
- A source editor still needs firmware compilation and flashing to apply changes. Forking the editor alone cannot give arbitrary live editing to firmware that lacks a runtime interface.

### Proposed first milestone

Build a local proof of concept using a **copy** of the real configuration. Before connecting it to the working repository, prove that opening and saving without edits preserves all assignments, includes, macros, behavior definitions, combos, and preprocessing directives.

Suggested improvements, not yet implemented:

1. Advantage360 physical layout with understandable layer names and key positions.
2. Visual editing for the user's custom macros and tap-and-hold actions.
3. Detect unreachable layers and missing return paths.
4. Preview the exact changes before saving, with backups/undo.
5. A Build button using the existing firmware workflow.
6. A separate, explicitly approved flashing process; saving/building must never automatically flash hardware.

Prefer a local-first tool to avoid recreating the maintainer's shared GitHub authentication/backend burden. Keep the existing keyboard repository for configuration; if proceeding with a fork, use a separate repository for the editor application itself.

## Tooling notes for the next agent

- The connected GitHub tools successfully read files and created the Studio branch/commit and build. They remain the preferred route for supported GitHub operations.
- Local `gh auth status` reported an invalid token. Do not expose credentials or assume CLI GitHub authentication works. Connected GitHub access worked independently.
- Default-access Docker inspection was denied access to its socket; Podman machine inspection was denied its lock file. No container engine was started or modified. GitHub Actions was used instead.
- No automatic approval rejection requiring user intervention occurred; the local access failures were bypassed by using the already-connected GitHub service.
- No subagents were used.
- No firmware was flashed, no pairing was cleared, no reset file was installed, and no Windows drivers or Chrome settings were changed.

## Suggested resumption prompt

> Read HANDOVER.md in /Users/ali/github/Adv360-Pro-ZMK. Help me choose between continuing the prepared ZMK Studio setup and building a local fork of Nick Coutsos's Keymap Editor. Preserve my custom layout and macros, explain changes, and ask before flashing either half. The Studio build succeeded, but nothing has been flashed. Chrome currently cannot see the keyboard's Studio serial connection.
