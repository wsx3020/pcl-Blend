[简体中文](README.md) | **English** | [繁體中文](README-ZH_TW.md)

<div align="center">

<img src="Plain Craft Launcher 2/Images/icon.png" alt="Logo" width="96" height="96">

# pcl-Blend

A Minecraft launcher built on top of PCL and PCL CE

[![Release](https://img.shields.io/github/v/release/wsx3020/pcl-Blend?style=flat-square&label=release)](https://github.com/wsx3020/pcl-Blend/releases)
[![Issues](https://img.shields.io/github/issues/wsx3020/pcl-Blend?style=flat-square)](https://github.com/wsx3020/pcl-Blend/issues)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square)](LICENSE)
[![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?style=flat-square)](https://get.dot.net/10)

[Download](https://github.com/wsx3020/pcl-Blend/releases/latest) ·
[Report an issue](https://github.com/wsx3020/pcl-Blend/issues/new/choose) ·
[Changelog](https://github.com/wsx3020/pcl-Blend/releases)

</div>

## About

**pcl-Blend** is a community fork of [PCL](https://github.com/Meloong-Git/PCL) (original author: 龙腾猫跃 / LTCat) built on top of [PCL CE](https://github.com/PCL-Community/PCL-CE). It focuses on UI clean-up, usability fixes and day-to-day polish.

- Version: **1.0.0** (upstream baseline: PCL CE 2.12.1)
- Platform: Windows 10 1809 (17763) or newer, requires [.NET 10 Desktop Runtime](https://get.dot.net/10)
- Single-file build: download and double-click, no installation

> This is an unofficial personal fork. It is not affiliated with the PCL or PCL CE teams. Please report problems to [this repository](https://github.com/wsx3020/pcl-Blend/issues), **not** upstream.

## Changes compared to upstream

### UI & theming

- **Unified accent colour**: the old light/dark "colour scheme" dropdowns were replaced by 11 accent swatches (Sky / Totoro Blue / Crash Blue / Cyan / Mint / Green / Lemon / Orange / Red / Rose / Purple); all colour resources are generated in LCH space and consumed through `DynamicResource`
- **Automatic accent extraction from wallpaper**: derives an accent hue from your custom background image (toggleable)
- **Removed the "sidebar position / sidebar features" settings**: the sidebar is a fixed left rail; both the legacy and "enhanced" sidebars and the collapse button code are gone
- **Restored the "Software info" page**, with the full credits list and an MCMod entry
- **Notification icon fix**: toasts drew no icon (stroke thickness forced to 0) and 4 icon assets were missing
- **Fullscreen gutter fix**: no more desktop wallpaper showing through the bottom-left corner in fullscreen
- **Consistent scrollbars on the resource detail page**, and no more scrollbar/card overlap

### Launching & instances

- **Graded file check**: instance files are now classified as Complete / Missing optional assets / Missing required files / Broken. Instances that merely lack optional assets are logged and launched instead of being blocked
- **Cancel-launch fix**: cancelling no longer lets the game get started anyway
- **Launch progress fix**: the stage label shows the innermost sub-task, with smoother progress and a wider label
- **Removed the "must sign in with a Microsoft account first" requirement**: you can create 正版 (Microsoft) / third-party (authlib-injector) / offline profiles directly. Per-instance login requirements that you set yourself are still honoured

### Misc

- **Removed the built-in AI assistant**: the top-bar entry, the side panel, the "send to AI" buttons on error dialogs and save reports, and the 11 related settings are gone
- **Multiplayer page fix**: clicking "Servers" in the left rail no longer bounces you back to the room list
- **Rebrand & update source**: renamed to pcl-Blend, update checks and feedback point at this repository

## Download

Grab `pcl-Blend-v<version>.exe` from [Releases](https://github.com/wsx3020/pcl-Blend/releases/latest).

- Single file, portable, double-click to run
- The release folder also ships a self-signed certificate (`BlendLauncher.cer`) and `安装证书信任.cmd`; run it once if you want to silence the "unknown publisher" prompt (**only if you trust this project**)

## Building from source

Requirements: Windows + [.NET 10 SDK](https://get.dot.net/10)

```powershell
git clone https://github.com/wsx3020/pcl-Blend.git
cd pcl-Blend

# Build the whole solution
dotnet build "Plain Craft Launcher 2.slnx" -c Debug -p:Platform=x64

# Publish a single-file Release build
dotnet publish "Plain Craft Launcher 2/Plain Craft Launcher 2.csproj" `
  -c Release -p:Platform=x64 -r win-x64 --self-contained `
  -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true `
  -o ./publish
```

The output goes to `./publish`, with `Plain Craft Launcher 2.exe` as the entry point.

> Note: binaries such as `Resources/linkd.exe` and `Native/pcl_lab_engine.dll` are **required build assets** (embedded as `EmbeddedResource`). Do not delete them.

## Repository layout

| Path                                | Description                                                     |
| ----------------------------------- | --------------------------------------------------------------- |
| `Plain Craft Launcher 2/`           | Main WPF application (.NET 10)                                  |
| `PCL.Core/`                         | Core library (config, networking, lifecycle, UI infrastructure) |
| `PCL.Core.SourceGenerators/`        | Source generators for config models                             |
| `PCL.Core.Test/`                    | Unit tests                                                      |
| `docs/`                             | Development and refactoring notes                               |
| `Plain Craft Launcher 2/Resources/` | Home page web assets, lab, icons, third-party resources         |

## License

- `Plain Craft Launcher 2/` keeps the upstream [PCL Distribution Limited License](Plain%20Craft%20Launcher%202/LICENCE)
- All other directories are under the [Apache License 2.0](LICENSE)
- Upstream copyright belongs to 龙腾猫跃 / PCL Community (PCL CE); this repository only modifies on top of it and keeps all original notices
- Third-party licences are listed in-app under Settings → Software info → Licenses, and in `Plain Craft Launcher 2/metadata.json`

## Credits

- **龙腾猫跃 (LTCat)** — author of PCL
- **PCL CE team (PCL-Community)** — maintainers of the community edition
- **美西螈开发团队** — previous maintainers of the PCL CE branch
- **Verse** — the Verse launcher project
- **[MCMod](https://www.mcmod.cn/)** — Chinese translations for mod names and related data
- **DeepSeek** — AI coding assistance
- All PCL / PCL CE contributors and bug reporters

## Feedback

- Bugs / feature requests: [Issues](https://github.com/wsx3020/pcl-Blend/issues/new/choose)
- Please attach the matching log file from `PCL/Log/` — it speeds up diagnosis a lot
