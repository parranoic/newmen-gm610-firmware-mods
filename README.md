# Newmen GM610 RGB fix and Fn+B battery indicator

On the supported GM610, this patch lets **Fn follow Enter’s RGB color and brightness** and **Tab show its configured color**. Both keys blend back into the lighting effect. Press **Fn+B** in Bluetooth mode to briefly show the battery level on the number row.

> [!CAUTION]
> **Flashing can permanently brick the keyboard.** All three variants were tested on one physical GM610. The patcher requires an exact match for both the stock application and the bootloader. Stop if either check fails.

**[Start with the Windows flashing guide](docs/WINDOWS.md)** for compatibility checks, a private backup, patching, verification and flashing. If a write failed or you want to restore the stock lighting, open **[Recovery and rollback](docs/RECOVERY.md)**.

## Choose a variant

Tab uses its own RGB color in every version. Choose which key Fn mirrors and whether you want the battery shortcut.

| Version | Fn mirrors | Fn+B battery display | Options for patch and verify |
| --- | --- | --- | --- |
| **v1.2 (default)** | Enter | Yes | Use the defaults |
| v1.1 | Enter | Off | `--no-battery` |
| v1.0 | Tab | Off | `--no-battery --fn-source tab` |

With v1.2, two, four, six, eight or ten number keys light green, then the regular effect returns. Ten keys indicate the highest charge band. When the firmware reports zero or supplies no reading, the lighting stays as it was. This was the observed behavior on wired USB.

## Project details

- [Technical notes and firmware fingerprints](docs/TECHNICAL.md) document the supported revision, the nine-byte RGB fix and the additional firmware code used by Fn+B.
- [Release history](CHANGELOG.md) records what changed and which behaviors were tested on hardware.
- The [offline Python patcher](patch_gm610.py) builds an image from your own private backup. Keep firmware dumps and generated images private.
- The project was developed with AI assistance and has had no formal code audit. The [MIT license](LICENSE) covers the project’s original code and documentation.
