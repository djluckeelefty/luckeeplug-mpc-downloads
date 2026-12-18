# LuckeePlug MPC Edition: build targets and hardware testing

## Audio plugins: December 16 collection

- **MPC Standalone builds:** The 23 releases in the [collection](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/collection-2026-12-16-beta) contain ARMv7 (Gen 1) and AArch64 (Gen 2) builds. Use a model and MPC OS combination that provides External Plugin Support, and follow the firmware target and setup steps for that exact release.
- **MPC Desktop builds:** Those GitHub SDK ZIPs also include Apple Silicon Mac VST2 for Akai MPC Desktop. That is a separate build, not proof of standalone hardware testing, and not a native VST3 build.
- **Hardware testing:** A Gen 1 or Gen 2 build is not a test result. If an exact release was hardware-tested, record the model, firmware and version separately. A Live III test is not a Live III-only restriction, nor evidence that every other model has been tested. MPC Sample support should only be claimed where the individual release documents it.

## LP Plugin Manager 1.1.5 Public Beta

Built for compatible 64-bit (Gen 2) MPC hardware running MPC OS 3.11 in Standalone mode with External Plugin Support enabled. MPC Live III: version 1.1.5 was confirmed to open and show all 25 catalog plugins. Other Gen 2 models have not been hardware-verified.

Do not install on Gen 1, MPC Sample, or MPC Desktop. This is the 64-bit Standalone beta, not a blanket claim that all Gen 2 models have passed installation, pairing, updating, and rollback testing.

[Download the current 1.1.5 public beta](https://github.com/djluckeelefty/luckeeplug-mpc-downloads/releases/tag/lp-plugin-manager-v1.1.5). Update to 1.1.5 to see newly added plugins. Refresh Catalog alone in 1.1.3 or earlier will not show them.

ZIP names or older package instructions that reference Live III reflect the test setup, not a Live III-only support claim. See the [official product and setup page](https://luckeelefty.com/apps-plugins/mpc-edition/plugin-manager).
