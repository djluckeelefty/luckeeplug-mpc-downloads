# LuckeePlug · The Plug Series MPC Edition

Official public beta downloads from DJ Luckee Lefty. One master ZIP per currently published Plug Series title, including the separate LP Plugin Manager utility. The master is a convenience archive containing the unchanged, original currently published platform ZIPs; it is not a new plugin build or additional hardware verification.

[Official plugin pages](https://luckeelefty.com/apps-plugins/mpc-edition) · [Compatibility and hardware testing](COMPATIBILITY.md) · [Support LuckeePlug](https://cash.app/$luckeelefty)

**Download the named Master ZIP**, not GitHub’s auto-generated source code archive. Extract the master ZIP, open START HERE and choose the nested package for your device/host. Read the original package’s installation instructions, licenses and notices. Do not install every included bundle, combine two versions, or leave duplicates in active scan folders. Back up the prior version and test in a new project.

## ✨ ALL-NEW — LP Desktop Plugin Manager · 1.1.4 Build 49 · Free Public Beta

**Your whole Mac plug-in collection. One powerful manager.** The completely revamped macOS app brings the LuckeePlug release library and installed plug-ins from third-party manufacturers together in one focused workspace. It is separate from the **LP Plugin Manager for MPC Standalone** listed in the master table below.

**[Official desktop app page and setup guide](https://luckeelefty.com/apps-plugins/luckeeplug)** · **[Build 49 public beta release / download](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/lp-desktop-plugin-manager-v1.1.4-build49-beta)** · Free, no email or payment required to download the app.

| Feature | What it does |
| --- | --- |
| **Installed — your entire inventory** | Discover installed LuckeePlug and third-party VST2 and VST3 plug-ins in separate format tabs. Search by name, manufacturer or path; inspect version, architecture, bundle identity and artwork where available. Distinguish genuine duplicate candidates from different formats. |
| **Library — LuckeePlug release library** | Browse current LuckeePlug releases by available formats and compatible architecture, see artwork, verify packages and install or update supported LuckeePlug plug-ins. Third-party downloads, updates and licensing remain with the original vendors. |
| **Advanced Management — protect what matters** | Review a wider installed inventory, including supported Audio Units and AAX paths. Mark essentials protected and inspect duplicate candidates or conflicting copies. Protection, shared-shell and ambiguous records are respected; nothing is removed merely by opening the app. |
| **Quarantine & recovery — clean up without losing control** | Move eligible plug-ins to recoverable quarantine, restore them when needed and review operation history. Scan + Rules can handle eligible exact same-path replacements; the older copy remains recoverable in Finder Trash. Permanent deletion is always manual. |
| **Formats — distinct destinations** | Conventional desktop plug-in bundles and supported MPC Desktop packages use separate installation paths. This is a macOS app, not an installer for physical MPC Standalone hardware; the separate MPC Plugin Manager is still available. |
| **Verified actions — know what's changing** | Inspect the selected plug-in, path and status before acting. Exact package checks, verification, rollback and operation history support recovery of eligible files. Close DAWs before modifying installed plug-ins. |

### Scan first. Act deliberately.

- **Scan Only:** refresh the installed inventory without moving or deleting plug-in files. Start here.
- **Scan + Rules:** apply configured quarantine rules and eligible exact-path replacement handling. Review rules, protected plug-ins and any open hosts first.
- Quarantine and Trash allow recovery. The app never empties Finder Trash or permanently deletes its contents. Finder's separate automatic cleanup setting is under your control. Preserve backups.

### First-time setup

1. Open `LP-Desktop-Plugin-Manager-1.1.4-Build49-Beta.dmg` and drag `LuckeePlug.app` into Applications. Quit and replace the original LuckeePlug desktop app if installed; the display name is now LP Desktop Plugin Manager and the original bundle identity and migration data are preserved.
2. Open the app and run **Scan Only** in Advanced Management. Review the installed products, formats and paths.
3. In **Advanced Management → Plugin Management**, select **Enable Plugin Management** when first needed. Approve the administrator request or background item in macOS System Settings, then choose **Test Secure Helper**; the helper should report Connected.
4. Close DAWs, protect essentials and review rules before applying them, uninstalling eligible bundles or restoring items. Use the LP Library for verified compatible LuckeePlug releases.

### Release and compatibility

- macOS 14 or later; Universal Apple Silicon and Intel binary. Apple Silicon hardware testing was completed on MacBook Pro in the preceding Build 48; first-time Build 49 installation, helper enrollment, secure test and Scan Only flow were confirmed by the owner on MacBook Air. The Intel pathway was tested using Rosetta translation, not physical Intel hardware. No Windows version.
- Developer ID signed, Apple-notarized and stapled DMG, verified. Size: 22,091,731 bytes (22.1 MB). SHA-256: `fff5e2a8f7d0bf0fa9fe1e0994dfb53c36694795b2998a4cac0086562bd709cc`.
- This is a public beta, not a guarantee of every Mac, plug-in or host. Report issues via [Customer Support on the app page](https://luckeelefty.com/apps-plugins/luckeeplug), read the [Privacy Policy](https://luckeelefty.com/luckeeplug-privacy-policy), or [support development](https://cash.app/$luckeelefty) if you wish. No third-party installers or licenses are supplied.

## Current master downloads

Versions and architecture coverage are specific to each actual public format. AS = Apple Silicon; Intel = Intel Mac; ARM32/ARM64 are native MPC builds. Actual hardware and firmware compatibility are separate from binary architecture. A blank format is not offered.

| Plugin | MPC Standalone | macOS VST2 | macOS VST3 | Master release |
| --- | --- | --- | --- | --- |
| [500 Rack Silver Strip](https://luckeelefty.com/apps-plugins/mpc-edition/500-rack) | 1.2.8 UI12 · ARM32, ARM64 | 1.2.8 UI12 · AS, Intel | 1.2.8 UI12 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/500-rack-mpc-1.2.8-ui12_vst2-1.2.8-ui12_vst3-1.2.8-ui12-43ab1107b7d660e9-master) · [UI12 preview](previews/500Rack-UI12.webp) |
| [Analog Reel](https://luckeelefty.com/apps-plugins/mpc-edition/analog-reel) | 1.6.3 · ARM32, ARM64 | 1.6.3 · AS, Intel | 1.6.4 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/analog-reel-mpc-1.6.3_vst2-1.6.3_vst3-1.6.4-a2698c26a64917de-master) |
| [Channel Strip](https://luckeelefty.com/apps-plugins/mpc-edition/channel-strip) | 1.6.5 · ARM32, ARM64 | 1.6.5 · AS | 1.6.5 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/channel-strip-mpc-1.6.5_vst2-1.6.5_vst3-1.6.5-61b5cf1d893bec5a-master) |
| [Drum Bus Console](https://luckeelefty.com/apps-plugins/mpc-edition/drum-bus) | 1.1.2 · ARM32, ARM64 | 1.1.2 · AS | 1.2.0 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/drum-bus-mpc-1.1.2_vst2-1.1.2_vst3-1.2.0-0aef14ac28c0e6d3-master) |
| [E Strip](https://luckeelefty.com/apps-plugins/mpc-edition/e-strip) | 1.0.8 · ARM32, ARM64 | 1.0.8 · AS, Intel | 1.0.8 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/e-strip-mpc-1.0.8_vst2-1.0.8_vst3-1.0.8-b8b3e8e5bf2f9506-master) |
| [Knock Theory](https://luckeelefty.com/apps-plugins/mpc-edition/knock-theory) | 1.1.7 · ARM32, ARM64 | 1.1.7 · AS, Intel | 1.1.7 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/knock-theory-mpc-1.1.7_vst2-1.1.7_vst3-1.1.7-82ffa665e38e7b85-master) |
| [L Bass](https://luckeelefty.com/apps-plugins/mpc-edition/l-bass) | 1.2.0 · ARM32, ARM64 | 1.2.0 · AS (Staple-R1 packaging) | 1.2.0 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/l-bass-mpc-1.2.0_vst2-1.2.0_vst3-1.2.0-7cd75c20c2f83db8-master) |
| [L Saturator](https://luckeelefty.com/apps-plugins/mpc-edition/l-saturator) | 1.1.1 · ARM32, ARM64 | 1.1.1 · AS, Intel | 1.1.0 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/l-saturator-mpc-1.1.1_vst2-1.1.1_vst3-1.1.0-e0b6b11eef15bb6e-master) |
| [LL-2A](https://luckeelefty.com/apps-plugins/mpc-edition/ll-2a) | 1.0.8 · ARM32, ARM64 | 1.0.9 · AS, Intel | 1.0.8 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/ll-2a-mpc-1.0.8_vst2-1.0.9_vst3-1.0.8-638bb1ea2ee4a9f7-master) |
| [LL76](https://luckeelefty.com/apps-plugins/mpc-edition/ll76) | 1.0.10 · ARM32, ARM64 | 1.0.11 · AS, Intel | 1.0.10 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/ll76-mpc-1.0.10_vst2-1.0.11_vst3-1.0.10-416af507c14a0544-master) |
| [Low End](https://luckeelefty.com/apps-plugins/mpc-edition/low-end) | 0.5.3 · ARM32, ARM64 | 0.5.3 · AS | — | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/low-end-mpc-0.5.3_vst2-0.5.3-4acbdee4bf19a38a-master) |
| [LP Air Supply](https://luckeelefty.com/apps-plugins/mpc-edition/lp-air-supply) | 0.1.2 · ARM32, ARM64 | 0.1.2 · AS, Intel | 0.1.2 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/lp-air-supply-mpc-0.1.2_vst2-0.1.2_vst3-0.1.2-5ef41c33003a4568-master) |
| [LP Chop Relay](https://luckeelefty.com/apps-plugins/mpc-edition/lp-chop-relay) | 0.1.4 · ARM32, ARM64 | 0.1.4 · AS, Intel | 0.1.4 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/lp-chop-relay-mpc-0.1.4_vst2-0.1.4_vst3-0.1.4-53734656e40d5787-master) |
| [LP Drumz](https://luckeelefty.com/apps-plugins/mpc-edition/lp-drumz) | 0.1.7 · ARM32, ARM64 | 0.1.7 · AS, Intel | 0.1.7 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/lp-drumz-mpc-0.1.7_vst2-0.1.7_vst3-0.1.7-d0827d2411493bcf-master) |
| [LP Effectz](https://luckeelefty.com/apps-plugins/mpc-edition/lp-effectz) | 0.1.3 · ARM32, ARM64 | 0.1.3 · AS, Intel | 0.1.3 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/lp-effectz-mpc-0.1.3_vst2-0.1.3_vst3-0.1.3-73ebd8d5ab3929d8-master) |
| [LP Frequency Mirror](https://luckeelefty.com/apps-plugins/mpc-edition/lp-frequency-mirror) | 0.2.0 · ARM32, ARM64 | 0.2.0 MAC-R2 · AS, Intel | 0.2.0 MAC-R2 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/lp-frequency-mirror-mpc-0.2.0_vst2-0.2.0-mac-r2_vst3-0.2.0-mac-r2-cf549c626485645c-master) · [MAC-R2 native editor](previews/LP-Frequency-Mirror-MAC-R2.webp) |
| [LP Keyz Maker](https://luckeelefty.com/apps-plugins/mpc-edition/lp-keyz-maker) | 1.1.12 · ARM32, ARM64 | 1.1.12 · AS, Intel | 1.1.12 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/lp-keyz-maker-mpc-1.1.12_vst2-1.1.12_vst3-1.1.12-14d89fdad778cb5a-master) |
| [LP Mic Preamp Rack](https://luckeelefty.com/apps-plugins/mpc-edition/lp-mic-preamp-rack) | 0.1.4 · ARM32, ARM64 | 0.1.3 · AS, Intel | 0.1.3 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/lp-mic-preamp-rack-mpc-0.1.4_vst2-0.1.3_vst3-0.1.3-de5297d7da3fc74e-master) |
| [LP Mod Console](https://luckeelefty.com/apps-plugins/mpc-edition/lp-mod-console) | 1.0.2 · ARM32, ARM64 | 1.0.2 · AS, Intel | 1.0.2 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/lp-mod-console-mpc-1.0.2_vst2-1.0.2_vst3-1.0.2-b683944462cc51f5-master) |
| [LP One Fader](https://luckeelefty.com/apps-plugins/mpc-edition/lp-one-fader) | 0.1.6 · ARM32, ARM64 | 0.1.6 · AS, Intel | 0.1.6 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/lp-one-fader-mpc-0.1.6_vst2-0.1.6_vst3-0.1.6-cbee5e37686b66a1-master) |
| [LP Plugin Manager](https://luckeelefty.com/apps-plugins/mpc-edition/plugin-manager) | 1.1.8 (OS 3.11 only) · ARM64 Gen 2 | — | — | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/lp-plugin-manager-mpc-1.1.8-272fb94937bf7ce3-master) |
| [LP Pressure](https://luckeelefty.com/apps-plugins/mpc-edition/lp-pressure) | 0.1.4 · ARM32, ARM64 | 0.1.4 · AS, Intel | 0.1.4 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/lp-pressure-mpc-0.1.4_vst2-0.1.4_vst3-0.1.4-970837c3c707bad0-master) |
| [LP Sound Vault](https://luckeelefty.com/apps-plugins/mpc-edition/lp-sound-vault) | 0.2.14 Browse-R1 · 64-bit MPC beta, Live III tested, other compatible models experimental | — | — | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/lp-sound-vault-mpc-0.2.14-browse-r1-64-bit-b22c3fc3da48c2bd-master) |
| [LP Vocals](https://luckeelefty.com/apps-plugins/mpc-edition/lp-vocals) | 0.2.3 · ARM32, ARM64 | 0.2.3 · AS | 0.2.3 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/lp-vocals-mpc-0.2.3_vst2-0.2.3_vst3-0.2.3-52efd7e1d93d92c0-master) |
| [LP-1A](https://luckeelefty.com/apps-plugins/mpc-edition/lp-1a) | 1.0.9 · ARM32, ARM64 | 1.0.9 · AS, Intel | 1.0.9 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/lp-1a-mpc-1.0.9_vst2-1.0.9_vst3-1.0.9-7c23f29fe0fa0a38-master) |
| [Luck Luck Boom](https://luckeelefty.com/apps-plugins/mpc-edition/luck-luck-boom) | 1.1.16 · ARM32, ARM64 | 1.1.15 · AS, Intel | 1.1.14 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/luck-luck-boom-mpc-1.1.16_vst2-1.1.15_vst3-1.1.14-a7b29e01cb4eceb4-master) |
| [Luckee Echo](https://luckeelefty.com/apps-plugins/mpc-edition/luckee-echo) | 1.2.4 · ARM32, ARM64 | 1.2.4 · AS, Intel | 1.2.4 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/luckee-echo-mpc-1.2.4_vst2-1.2.4_vst3-1.2.4-89bc4fe250ebb8e3-master) |
| [LP Stringz](https://luckeelefty.com/apps-plugins/mpc-edition/luckee-strings) | 1.4.9 · ARM32, ARM64 | 1.4.9 · AS, Intel | 1.4.9 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/luckee-strings-mpc-1.4.9_vst2-1.4.9-r6d_vst3-1.4.9-r6d-6679f87660dae0d4-master) |
| [LuckeePlugQ 2](https://luckeelefty.com/apps-plugins/mpc-edition/luckeeplugq-2) | 1.2.6 · ARM32, ARM64 | 1.2.6 Mac-R8 · AS, Intel | 1.2.6 Mac-R8 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/luckeeplugq-2-mpc-1.2.6_vst2-1.2.6-mac-r8_vst3-1.2.6-mac-r8-20dfa301ac9f100d-master) · [Mac-R8 native editor](previews/LuckeePlugQ2-Mac-R8.webp) |
| [M-Verb](https://luckeelefty.com/apps-plugins/mpc-edition/m-verb) | 1.7.4 · ARM32, ARM64 | 1.7.4 · AS | 1.7.4 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/m-verb-mpc-1.7.4_vst2-1.7.4_vst3-1.7.4-98db5ac3ef730d68-master) |
| [Master Bus Comp](https://luckeelefty.com/apps-plugins/mpc-edition/master-bus-comp) | 1.6.8 · ARM32, ARM64 | 1.6.8 · AS | 1.6.8 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/master-bus-comp-mpc-1.6.8_vst2-1.6.8_vst3-1.6.8-cbf831264d46998f-master) |
| [Master Luckee](https://luckeelefty.com/apps-plugins/mpc-edition/master-luckee) | 0.2.11 · ARM32, ARM64 | 0.2.11 · AS | 0.2.12 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/master-luckee-mpc-0.2.11_vst2-0.2.11_vst3-0.2.12-01eeaa994a04ed30-master) |
| [My MPC Rack 6](https://luckeelefty.com/apps-plugins/mpc-edition/my-mpc-rack) | 2.3.4 · ARM32, ARM64 | 2.3.4 · AS | 2.3.4 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/my-mpc-rack-mpc-2.3.4_vst2-2.3.4_vst3-2.3.4-89dd6df5c0b2a147-master) |
| [Reel Tape](https://luckeelefty.com/apps-plugins/mpc-edition/reel-tape) | 1.0.9 · ARM32, ARM64 | 1.0.9 · AS, Intel | 1.0.9 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/reel-tape-mpc-1.0.9_vst2-1.0.9_vst3-1.0.9-e03780b34a1e4ef8-master) |
| [Vocal Architect](https://luckeelefty.com/apps-plugins/mpc-edition/vocal-architect) | 1.0.13 · ARM32, ARM64 | 1.0.13 · AS | 1.0.15 · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/vocal-architect-mpc-1.0.13_vst2-1.0.13_vst3-1.0.15-39011c8b7a95318b-master) |
| [Voice of Luckee](https://luckeelefty.com/apps-plugins/mpc-edition/voice-of-luckee) | 1.4.4 · ARM32, ARM64 | 1.4.4 · AS, Intel | 1.4.3 wrapper / 1.4.4 engine · AS, Intel | [Master ZIP release](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/voice-of-luckee-mpc-1.4.4_vst2-1.4.4_vst3-1.4.3-06084d96575c6bdc-master) |

### Important scope and compatibility notes

- LP Plugin Manager is Gen 2 ARM64 MPC Standalone on MPC OS 3.11 only. Gen 1, MPC Sample and desktop are not supported. The original ZIP may include additional bytes; these do not extend supported scope.
- LuckeePlugQ 2 (WtEQ) is the sole current LuckeePlugQ product, for MPC Standalone. The prior Qmpc identity is retired; it is not automatically migrated by WtEQ. Preserve old project and installer backups and contact support if recovery is needed.
- Some old combined original archives include an embedded VST2 copy; if a separately listed newer desktop VST2 is included, use that preferred package and never install both. A VST3 bundle’s internal engine is not a separately installable VST2.
- Original desktop signatures are preserved. Current master manifests document signature and staple checks, including any unresolved staple status. A new master wrapper is not a new notarization, a new bug-fix build or a physical Intel/MPC test.
- Existing individual release files, release pages, and earlier collection downloads below are historical and subject to retirement; withdrawn products are not listed as current downloads. They may not be the current recommended versions. No proprietary source code is distributed here.

## Historical release reference (original December 16 collection and subsequent individual releases)

The following historical documentation describes the collection as first published, excluding the retired Qmpc product’s active download links; it is not the current master-download catalog or supported targets. Use the table above for current public releases. Older references to “current” apply only to that historical snapshot.

### Original December 16 collection README

Official public beta downloads from DJ Luckee Lefty for compatible MPC Standalone hardware and Akai MPC Desktop on Apple Silicon.

**Current utility: [LP Plugin Manager 1.1.5 Public Beta](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/lp-plugin-manager-v1.1.5).** Update to 1.1.5 to see newly added plugins. Refresh Catalog alone in 1.1.3 or earlier will not show them.

![Official Master Luckee product preview](previews/MasterLuckee.webp)

[Official plugin pages](https://luckeelefty.com/apps-plugins/mpc-edition) · [December 16 collection (23 plugins)](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/collection-2026-12-16-beta) · [Support LuckeePlug](https://cash.app/$luckeelefty)

Each versioned SDK ZIP contains **Gen 1 (ARMv7), Gen 2 (AArch64), Apple-signed and notarized Apple Silicon MPC Desktop VST2**, install instructions and the package’s original licenses and notices. Download the named asset, not GitHub’s auto-generated source archives. No proprietary source code is distributed here. Intel Mac, Windows, native VST3 and the separate MPC Plugin Manager are not part of this collection. The original website download flow is unchanged.

**Build targets are not a hardware test list.** An exact release tested on MPC Live III is not restricted to it solely because it was the test device. See [Compatibility and hardware testing](COMPATIBILITY.md) for the distinction and the Manager’s separate Gen 2 target.

## December 16 collection snapshot

| Plugin | Individual release | Combined release download | Official promo preview |
| --- | --- | --- | --- |
| [500 Rack](https://luckeelefty.com/apps-plugins/mpc-edition/500-rack) | [1.2.8](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/500-rack-v1.2.8) | [ZIP](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/download/collection-2026-12-16-beta/500Rack-1.2.8-mpc-sdk.zip) | [Preview](previews/500Rack.webp) |
| [Analog Reel](https://luckeelefty.com/apps-plugins/mpc-edition/analog-reel) | [1.6.3](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/analog-reel-v1.6.3) | [ZIP](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/download/collection-2026-12-16-beta/AnalogReel-1.6.3-mpc-sdk.zip) | [Preview](previews/AnalogReel.webp) |
| [Channel Strip](https://luckeelefty.com/apps-plugins/mpc-edition/channel-strip) | [1.6.5](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/channel-strip-v1.6.5) | [ZIP](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/download/collection-2026-12-16-beta/ChannelStrip-1.6.5-mpc-sdk.zip) | [Preview](previews/ChannelStrip.webp) |
| [Drum Bus Console](https://luckeelefty.com/apps-plugins/mpc-edition/drum-bus) | [1.1.2](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/drum-bus-v1.1.2) | [ZIP](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/download/collection-2026-12-16-beta/DrumBusConsole-1.1.2-mpc-sdk.zip) | [Preview](previews/DrumBusConsole.webp) |
| [E-Strip](https://luckeelefty.com/apps-plugins/mpc-edition/e-strip) | [1.0.7](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/e-strip-v1.0.7) | [ZIP](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/download/collection-2026-12-16-beta/EStrip-1.0.7-mpc-sdk.zip) | [Preview](previews/EStrip.webp) |
| [Knock Theory](https://luckeelefty.com/apps-plugins/mpc-edition/knock-theory) | [1.1.7](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/knock-theory-v1.1.7) | [ZIP](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/download/collection-2026-12-16-beta/KnockTheory-1.1.7-mpc-sdk.zip) | [Preview](previews/KnockTheory.webp) |
| [L Saturator](https://luckeelefty.com/apps-plugins/mpc-edition/l-saturator) | [1.0.7](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/l-saturator-v1.0.7) | [ZIP](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/download/collection-2026-12-16-beta/LSaturator-1.0.7-mpc-sdk.zip) | [Preview](previews/LSaturator.webp) |
| [LL-2A](https://luckeelefty.com/apps-plugins/mpc-edition/ll-2a) | [1.0.8](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/ll-2a-v1.0.8) | [ZIP](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/download/collection-2026-12-16-beta/LL2A-1.0.8-mpc-sdk.zip) | [Preview](previews/LL2A.webp) |
| [LL76](https://luckeelefty.com/apps-plugins/mpc-edition/ll76) | [1.0.10](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/ll76-v1.0.10) | [ZIP](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/download/collection-2026-12-16-beta/LL76-1.0.10-mpc-sdk.zip) | [Preview](previews/LL76.webp) |
| [Low End](https://luckeelefty.com/apps-plugins/mpc-edition/low-end) | [0.5.3](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/low-end-v0.5.3) | [ZIP](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/download/collection-2026-12-16-beta/LowEnd-0.5.3-mpc-sdk.zip) | [Preview](previews/LowEnd.webp) |
| [LP Vocals](https://luckeelefty.com/apps-plugins/mpc-edition/lp-vocals) | [0.2.3](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/lp-vocals-v0.2.3) | [ZIP](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/download/collection-2026-12-16-beta/LPVocals-0.2.3-mpc-sdk.zip) | [Preview](previews/LPVocals.webp) |
| [LP-1A](https://luckeelefty.com/apps-plugins/mpc-edition/lp-1a) | [1.0.9](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/lp-1a-v1.0.9) | [ZIP](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/download/collection-2026-12-16-beta/LP1A-1.0.9-mpc-sdk.zip) | [Preview](previews/LP1A.webp) |
| [Luck Luck Boom](https://luckeelefty.com/apps-plugins/mpc-edition/luck-luck-boom) | [1.1.14](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/luck-luck-boom-v1.1.14) | [ZIP](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/download/collection-2026-12-16-beta/LuckLuckBoom-1.1.14-mpc-sdk.zip) | [Preview](previews/LuckLuckBoom.webp) |
| [Luckee Echo](https://luckeelefty.com/apps-plugins/mpc-edition/luckee-echo) | [1.2.4](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/luckee-echo-v1.2.4) | [ZIP](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/download/collection-2026-12-16-beta/LuckeeEcho-1.2.4-mpc-sdk.zip) | [Preview](previews/LuckeeEcho.webp) |
| [LP Stringz](https://luckeelefty.com/apps-plugins/mpc-edition/luckee-strings) | [1.4.9](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/luckee-strings-v1.4.9-mpc-beta) | [ZIP](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/download/luckee-strings-v1.4.9-mpc-beta/LuckeePlug-LP-Stringz-1.4.9-MPC-Standalone-Beta.zip) | [Preview](https://luckeelefty.com/mpc-promo/lp-stringz-149-software.png) |
| [M-Verb](https://luckeelefty.com/apps-plugins/mpc-edition/m-verb) | [1.7.4](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/m-verb-v1.7.4) | [ZIP](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/download/collection-2026-12-16-beta/MVerb-1.7.4-mpc-sdk.zip) | [Preview](previews/MVerb.webp) |
| [Master Bus Comp](https://luckeelefty.com/apps-plugins/mpc-edition/master-bus-comp) | [1.6.8](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/master-bus-comp-v1.6.8) | [ZIP](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/download/collection-2026-12-16-beta/MasterBusComp-1.6.8-mpc-sdk.zip) | [Preview](previews/MasterBusComp.webp) |
| [Master Luckee](https://luckeelefty.com/apps-plugins/mpc-edition/master-luckee) | [0.2.11](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/master-luckee-v0.2.11) | [ZIP](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/download/collection-2026-12-16-beta/MasterLuckee-0.2.11-mpc-sdk.zip) | [Preview](previews/MasterLuckee.webp) |
| [My MPC Rack 6](https://luckeelefty.com/apps-plugins/mpc-edition/my-mpc-rack) | [2.3.4](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/my-mpc-rack-v2.3.4) | [ZIP](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/download/collection-2026-12-16-beta/MyMPCRack6-2.3.4-mpc-sdk.zip) | [Preview](previews/MyMPCRack6.webp) |
| [Reel Tape](https://luckeelefty.com/apps-plugins/mpc-edition/reel-tape) | [1.0.9](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/reel-tape-v1.0.9) | [ZIP](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/download/collection-2026-12-16-beta/ReelTape-1.0.9-mpc-sdk.zip) | [Preview](previews/ReelTape.webp) |
| [Vocal Architect](https://luckeelefty.com/apps-plugins/mpc-edition/vocal-architect) | [1.0.13](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/vocal-architect-v1.0.13) | [ZIP](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/download/collection-2026-12-16-beta/VocalArchitect-1.0.13-mpc-sdk.zip) | [Preview](previews/VocalArchitect.webp) |
| [Voice of Luckee](https://luckeelefty.com/apps-plugins/mpc-edition/voice-of-luckee) | [1.4.3](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/voice-of-luckee-v1.4.3) | [ZIP](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/download/collection-2026-12-16-beta/VoiceofLuckee-1.4.3-mpc-sdk.zip) | [Preview](previews/VoiceofLuckee.webp) |

Use supported hardware/firmware and follow the install instructions in each ZIP. Test in a new project first and move prior copies outside scan folders. These releases are public betas. Only verified, version-specific hardware records belong in `tested.json`; a download or software check is not hardware approval.

The combined collection is the starting point for catalog readers. Individual release pages are kept for per-plugin notes and downloads.

## LP Plugin Manager · standalone utility

[LP Plugin Manager 1.1.5 Public Beta](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/lp-plugin-manager-v1.1.5) is a separate download. Built for compatible 64-bit (Gen 2) MPC hardware running MPC OS 3.11 in Standalone mode with External Plugin Support enabled. MPC Live III: version 1.1.5 was confirmed to open and show all 25 catalog plugins. Other Gen 2 models have not been hardware-verified. Pair by QR code, then browse, install, update, or roll back LuckeePlug MPC Edition plugins. This is not a desktop app or a Gen 1 release. See the [compatibility note](COMPATIBILITY.md) and the [official setup guide](https://luckeelefty.com/apps-plugins/mpc-edition/plugin-manager).

![Official LP Plugin Manager promo preview](previews/LPPluginManager.webp)

## Additional MPC Standalone releases

These are separate from the 23-plugin combined collection. Each ZIP includes ARMv7 and AArch64 builds for compatible MPC Standalone hardware with External Plugin Support. Desktop versions are not included. MPC Live III was tested; the tested device is not an exclusive compatibility restriction.

| Plugin | Public beta | Standalone download | Hardware tested |
| --- | --- | --- | --- |
| L Bass · Harmonic Bloom | [1.2.0](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/l-bass-v1.2.0) | [ZIP](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/download/l-bass-v1.2.0/L-Bass-1.2.0-mpc-sdk.zip) | MPC Live III |
| LP Mod Console · Copper Sweep | [1.0.0](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/lp-mod-console-v1.0.0) | [ZIP](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/download/lp-mod-console-v1.0.0/LP-Mod-Console-1.0.0-mpc-sdk.zip) | MPC Live III |
| L Saturator · Ice Tube | [1.1.0](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/l-saturator-v1.1.0) | [ZIP](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/download/l-saturator-v1.1.0/L-Saturator-1.1.0-mpc-sdk.zip) | MPC Live III |

**L Bass 1.2.0 desktop add-on:** [Apple Silicon MPC Desktop VST2 ZIP](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/download/l-bass-v1.2.0/L-Bass-1.2.0-macos-arm64-vst2.zip), tested in Akai MPC Desktop on Apple Silicon.

**LP Mod Console 1.0.0 desktop add-on:** [Apple Silicon MPC Desktop VST2 ZIP](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/download/lp-mod-console-v1.0.0/LP-Mod-Console-1.0.0-macos-arm64-vst2.zip), tested in Akai MPC Desktop on Apple Silicon.

**L Saturator 1.1.0 desktop add-on:** [Apple Silicon MPC Desktop VST2 ZIP](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/download/l-saturator-v1.1.0/L-Saturator-1.1.0-macos-arm64-vst2.zip). This is separate from its Standalone ZIP and was tested in Akai MPC Desktop on Apple Silicon. The separate [Intel Mac MPC Desktop VST2 ZIP](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/download/l-saturator-v1.1.0/L-Saturator-1.1.0-macos-x86_64-vst2.zip) passed VST2 host testing under Rosetta; MPC Desktop on Intel hardware has not been tested.

The [L Saturator 1.0.7 public beta](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/l-saturator-v1.0.7), including its Apple Silicon MPC Desktop build, remains available above and in the unchanged collection.
