# Astraea

Astraea is a Qt/C++ desktop app for flight simulation. It hosts local tools, charts, flight data and third-party extensions as plugins in one window.

## Features

- Qt Widgets and C++17
- Project layout for Windows, Linux and macOS
- Segoe UI styling
- Qt/C++ plugin ABI in `src/plugins/plugininterface.h`
- Finds native plugins and external plugin entries on its own
- The sidebar lists one page per plugin
- Optional Qlementine integration
- Windows packaging with Qt runtime deployment through `windeployqt`

## Build

Requirements:

- Qt 5.15+ or Qt 6 with Widgets and Network
- CMake 3.21+
- A C++17 compiler

```bash
cmake -S . -B build -DASTRAEA_FETCH_QLEMENTINE=ON
cmake --build build --config Release
```

When Qlementine is not available, set `ASTRAEA_FETCH_QLEMENTINE=OFF` and Astraea uses its built-in dark theme.

On Windows, enable Qt deployment to place the Qt runtime beside the executable:

```powershell
cmake -S . -B build -G Ninja `
  -DCMAKE_CXX_COMPILER="I:/Qt/Tools/mingw1310_64/bin/g++.exe" `
  -DCMAKE_PREFIX_PATH="I:/Qt/6.11.2/mingw_64" `
  -DASTRAEA_DEPLOY_QT=ON
cmake --build build --config Release
```

## Plugin directory

Put plugins in the `plugins/` directory next to `astraea.exe`. The Settings page can rescan the directory, and installed plugins show up in the sidebar.

## Plugin types

### Native Qt/C++ plugin

Native plugins can be built as `.dll`, `.so`, or `.dylib` files using the interface in `src/plugins/plugininterface.h`.

### Manifest plugin

The host also supports `*.astraea.json` manifests:

```json
{
  "id": "charts.example",
  "name": "Charts Example",
  "description": "A web-based chart service",
  "type": "web",
  "entry": "https://example.com/"
}
```

Supported manifest types include `exe`, `app`, `command`, `web`, `url`, `html`, `page`, `folder`, and `script`.

Manifest entries may use relative paths inside a plugin folder. Executable and script plugins support `arguments`; script plugins also require an `interpreter` field.

### Direct plugin files

The host can also discover these files without a manifest:

- `.dll`, `.so`, `.dylib`
- `.exe`, `.com`, `.bat`, `.cmd`
- `.html`, `.htm`, `.url`

External applications and scripts run with the current user's permissions, so only run plugins you trust.

## Runtime output

The Windows output directory contains:

```text
build/bin/
├─ astraea.exe
├─ Qt6Core.dll
├─ Qt6Gui.dll
├─ Qt6Widgets.dll
├─ platforms/
├─ styles/
├─ imageformats/
└─ plugins/
```
