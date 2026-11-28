# LOQ Game Mode

A Windows app that switches a **Lenovo LOQ (Intel Raptor Lake + RTX 5060 Laptop GPU)** to gaming mode with one click, and back with one click.

It also starts on other computers, but warns you that it was not made for them.

## What it changes

| Setting | What it does | Reversible |
|---|---|---|
| Top-performance power plan | "Ultimate Performance" plan (or "High performance" if that is missing) | yes, back to the previous plan |
| Lenovo performance mode | Lenovo GameZone "Performance" mode (same as Fn+Q) | yes, back to the previous mode |
| Windows Game Mode | The running game gets priority | yes |
| Hardware-accelerated GPU scheduling (HAGS) | Lower latency, needed for DLSS 3 frame generation (needs a restart) | yes |
| Background recording (Game DVR) off | No continuous background video recording | yes |
| Optimizations for windowed games | Fast presentation and VRR in windowed/borderless mode | yes |
| Mouse acceleration off | Consistent mouse movement, more precise aiming | yes |

Also:

- **Add a game (NVIDIA GPU):** the chosen `.exe` always runs on the RTX 5060, not on the Intel integrated GPU (Windows graphics setting "High performance").
- **System info:** model, CPU, memory, GPUs and the exact NVIDIA driver version.
- **Drivers:** quick links to download the NVIDIA App and to the Lenovo support page.

Every original value is saved in `C:\ProgramData\LoqJatekMod\mentes.json` before a change; the **Restore everything** button restores from it. If a restore fails, the saved value stays and you can try again later. **On uninstall the installer restores everything first**, and only then deletes the backup.

The per-user settings (Game Mode, Game DVR, mouse, per-game GPU) apply to the signed-in account. If you enter **another** administrator account in the UAC prompt, they are set for that account instead, so run it from your own account with admin rights.

On purpose it does **not** touch Windows Defender, memory integrity (VBS), disabling services or telemetry, because those carry security or stability risks.

## Install

Download `LoqJatekMod-<version>-telepito.exe` from the [Releases](https://github.com/Botirocky/loq-jatek-mod/releases) page and run it. It needs admin rights (registry, power plan, Lenovo WMI). The app is self-contained; you do not need to install .NET.

## Build

```
dotnet publish src/LoqJatekMod -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -o publish
"C:\Program Files (x86)\Inno Setup 6\ISCC.exe" installer\LoqJatekMod.iss
```

GitHub Actions builds and releases the installer for every `v*` tag.

The user interface is in Hungarian.

## License

MIT
