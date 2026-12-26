# NulConnect for Windows

[![License: AGPL v3](https://img.shields.io/badge/License-AGPLv3-blue.svg)](LICENSE)

NulConnect for Windows is a third-party, open-source Windows client for **Sangfor aTrust** (深信服 aTrust) zero-trust access services. It provides a native desktop interface for logging in to an aTrust server, managing the session, and reaching the internal resources it publishes, either through a local proxy or through a system-wide tunnel. It is the Windows port of the macOS [NulConnect](https://github.com/jsjtsty/NulConnect) app.

> **Disclaimer:** This is an unofficial project. It is not affiliated with, endorsed by, or supported by Sangfor Technologies. "aTrust" and "Sangfor" are trademarks of their respective owners. Use it only with services you are authorized to access.

[简体中文](README.zh-CN.md)

## Download

Get the latest build from [Releases](https://github.com/jsjtsty/NulConnect-Windows/releases):

- `NulConnect-<version>-setup.exe`: installer. Installs to `%ProgramFiles%\NulConnect` and registers the privileged helper service, so VPN mode needs no further authorization.
- `NulConnect-<version>-win-x64.zip`: portable build. The app installs the helper on first use (one administrator prompt).
- `SHA256SUMS.txt`: checksums of the files above.

The binaries are not code-signed, so Windows SmartScreen may show a warning the first time you run them.

## Features

- Native Win32 application: Direct2D and DirectWrite with custom-drawn Fluent-style controls, no .NET, WinUI, or Windows App SDK
- Mica and acrylic backdrops on Windows 11, light and dark themes, per-monitor DPI awareness
- Password, SMS, and web-based single sign-on (Microsoft Edge WebView2, with an Internet Explorer engine fallback)
- Persistent session storage protected with DPAPI, and session resumption
- Local proxy mode with optional Windows system-proxy integration, either for all traffic or through a PAC script that sends only intranet resources to the proxy
- VPN/TUN mode for system-wide traffic routing, based on Wintun, per-domain DNS through NRPT, and fake-IP DNS so domain-based resources work
- IPv4 tunnelling only; IPv6 packets are dropped rather than tunnelled
- Connect on launch and clean up VPN state left by a crashed session
- Optional silent re-login via SSO. **General → Defer Background Sign-In** is off by default. Turn it off during a hidden sign-in to show the current window immediately.
- Notification-area icon with a quick-access flyout
- Diagnostic logging switch, and one-click export of the logs as a zip file
- Installer and portable builds
- English, Simplified Chinese, Traditional Chinese, Japanese, German, French, and Spanish

The application delegates aTrust protocol, authentication, resource, and transport operations to the [libreatrust](https://github.com/jsjtsty/libreatrust) Rust library. Privileged platform operations (the TUN adapter, routes, and DNS) are handled by [nulconnect-helper](https://github.com/jsjtsty/nulconnect-helper), which runs as a Windows service.

## Requirements

- Windows 10 or later, x64. Windows 7 is not supported.
- [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) for web sign-in. Without it, the app falls back to the Internet Explorer engine.
- Administrator authorization to install the helper, which VPN mode needs.

Building requires Visual Studio 2026 with the **Desktop development with C++** workload (MSVC v145 toolset and a Windows 10/11 SDK), plus network access to download the prebuilt dependencies.

## Build locally

```powershell
git clone https://github.com/jsjtsty/NulConnect-Windows.git
cd NulConnect-Windows
powershell -ExecutionPolicy Bypass -File tools\update-dependencies.ps1
msbuild NulConnect.slnx /p:Configuration=Release /p:Platform=x64
```

You can also open `NulConnect.slnx` in Visual Studio. Each build checks local dependency versions and downloads missing or mismatched packages. The output, including `reatrust.dll`, `nulconnect-helper.exe` and `wintun.dll`, is placed in `build\x64\<Configuration>\`.

Both the app and the Rust components link the C runtime statically, so the Visual C++ Redistributable is not required.

## Packaging

```powershell
powershell -ExecutionPolicy Bypass -File tools\package.ps1
```

Builds the Release configuration and writes two files to `dist\`: an [Inno Setup 6](https://jrsoftware.org/isinfo.php) installer (`installer\NulConnect.iss`) and a portable zip. Use `-SkipBuild` to package an existing build. Releases are published from a local build with the `gh` command line tool.

## Dependencies

The prebuilt dependencies are stored under `lib\`, which is ignored by Git. `tools\update-dependencies.ps1` downloads them:

| Dependency | Version | Source |
|---|---|---|
| [libreatrust](https://github.com/jsjtsty/libreatrust) | v0.3.6 | GitHub Releases |
| [nulconnect-helper](https://github.com/jsjtsty/nulconnect-helper) | v0.3.4 | GitHub Releases |
| [Wintun](https://www.wintun.net/) | 0.14.1 | wintun.net (SHA-256 pinned) |
| [WebView2 SDK](https://www.nuget.org/packages/Microsoft.Web.WebView2) | 1.0.4191.47 | NuGet (SHA-256 pinned) |
| [nlohmann/json](https://github.com/nlohmann/json) | v3.12.0 | GitHub Releases (SHA-256 pinned) |

To download the pinned Rust components manually:

```powershell
powershell -ExecutionPolicy Bypass -File tools\update-dependencies.ps1 -LibreatrustVersion v0.3.6 -HelperVersion v0.3.4
```

Script arguments apply to that invocation only. To build with other compatible versions, set `LIBREATRUST_VERSION` and `NULCONNECT_HELPER_VERSION` in the build environment. Pass `-Force` to download again.

## Repository layout

```
NulConnect.slnx            Visual Studio solution
NulConnect/
  res/                     icon, manifest, version resource, Windows strings
  src/app/                 entry point, single instance, notification-area icon
  src/atr/                 C++ wrapper of the libreatrust C API
  src/core/                strings, logging, dispatcher, localization, platform helpers
  src/model/               app state machine, stores, auth, proxy, helper client, tunnel
  src/ui/                  Direct2D rendering, theme, widgets and controls
  src/windows/             main window, pages, flyout, sign-in window
installer/                 Inno Setup script and Chinese language files
tools/
  update-dependencies.ps1  downloads lib\
  package.ps1              builds the installer and the portable zip
  gen-localization.py      regenerates the string table from the macOS app's .strings files
  check-strings.py         lists strings used in code but missing from the table
  make-icon.ps1            builds the .ico from the macOS icon artwork
  fake-cas-server.py       local server for testing sign-in callback capture
  capture-window.ps1       captures a window to PNG (UI checks)
  post-click.ps1           sends a click to a window (UI checks)
```

`gen-localization.py` and `make-icon.ps1` read from a checkout of the [macOS app](https://github.com/jsjtsty/NulConnect). Windows-specific strings live in `NulConnect/res/strings-windows.json`.

## Data locations

- Settings, profile and the DPAPI-protected session: `%APPDATA%\NulConnect`
- Logs: `%LOCALAPPDATA%\NulConnect\Logs` (app and library), `%ProgramData%\NulConnect\Logs` (helper)
- Installed helper: `%ProgramFiles%\NulConnect\Helper`

## Related projects

- [NulConnect](https://github.com/jsjtsty/NulConnect): the macOS app
- [libreatrust](https://github.com/jsjtsty/libreatrust): protocol and transport library
- [nulconnect-helper](https://github.com/jsjtsty/nulconnect-helper): privileged helper

## License

NulConnect for Windows is licensed under the GNU Affero General Public License v3.0. See [LICENSE](LICENSE).

Third-party components keep their own licenses: Wintun (prebuilt binaries license), the WebView2 SDK (BSD-style Microsoft license) and nlohmann/json (MIT).
