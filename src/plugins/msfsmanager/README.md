# MSFS 2024 Add-on Manager

This native Astraea plugin scans the Microsoft Flight Simulator 2024 `Community`
folder when its page is opened.

## Features

- Detects `InstalledPackagesPath` from the MSFS 2024 `UserCfg.opt` file.
- Lists first-level Community packages and their approximate size.
- Enables/disables packages by adding or removing `.disabled`; nothing is
  deleted.
- Opens a selected package or the Community folder in Windows Explorer.
- Installs PMDG livery ZIP archives into a new `pmdg-<package-name>` Community
  package. ZIP extraction uses Windows' built-in `tar` command, and the install
  stops if extraction fails.
- Lets you pick the Community folder by hand when detection fails.

The installer does not download liveries from third-party sites, run package
files, or overwrite an existing package.
