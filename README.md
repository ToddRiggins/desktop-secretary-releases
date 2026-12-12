<p align="center">
  <img src="banner.svg" alt="Desktop Secretary — tabbed desktop groups for Windows" width="100%">
</p>

<p align="center">
  <a href="https://toddriggins.github.io/desktop-secretary-releases/">
    <img alt="Download Desktop Secretary 0.6.29" src="https://img.shields.io/badge/Download-0.6.29-46d39a?style=for-the-badge">
  </a>
  <a href="https://github.com/ToddRiggins/desktop-secretary">
    <img alt="Source repository" src="https://img.shields.io/badge/Source-desktop--secretary-62cdfd?style=for-the-badge">
  </a>
  <img alt="Windows 10/11" src="https://img.shields.io/badge/Windows-10%20%2F%2011-a78bfa?style=for-the-badge">
  <img alt="MIT License" src="https://img.shields.io/badge/license-MIT-f4c76b?style=for-the-badge">
</p>

# Desktop Secretary — downloads & update feed

This **public** repository hosts the installers, release notes, and the update
feed for **Desktop Secretary**.

The application source code lives in the source repository:

➡️ **[ToddRiggins/desktop-secretary](https://github.com/ToddRiggins/desktop-secretary)**

⬅️ From the source repository, use the **Releases & update feed** link to come
back here.

## ⬇️ Latest release

**Desktop Secretary 0.6.29**

<p align="center">
  <img src="group-preview.png" alt="Desktop Secretary group with Work, Games, and Archive tabs, header hide/roll-up buttons, real files, and the current status bar" width="760">
</p>

- [Open the download page](https://toddriggins.github.io/desktop-secretary-releases/)
- [Release notes](https://github.com/ToddRiggins/desktop-secretary-releases/releases/tag/v0.6.29)

The installer is per-user and does not require administrator rights. It
installs to `%LOCALAPPDATA%\Programs\Desktop Secretary`, adds Start-menu and
optional desktop shortcuts, and registers an uninstaller in Windows Settings →
Apps.

### What’s new

- Clicking or moving a group raises it above other groups while keeping it below normal apps.
- The raised order is preserved through group moves and resizes.
- The group surface is more opaque so groups behind it do not bleed through.
- Flat hide and roll-up/expand buttons now sit at the group header's top right.
- Show all groups and Quick-hide groups moved to the tray menu.
- Peek groups, Reopen hidden tab, and Delete hidden group were removed from the group menu.
- Tray menu lists every group alphabetically with a rounded tab-color name; selecting one shows or hides that group.
- Tray and group menus use a dark background with no white popup outline.
- Diagnostics is back in the tray menu; group menus keep only group-related actions.
- Details and List views reserve space between right-aligned text and the scrollbar.
- Clicking outside a group clears its item selection and highlight.
- A stale development autostart entry no longer starts a second empty group at login.
- Per-tab Large/Medium/Small icons, List, and Details views.
- Status bar drive free space plus separate file and folder counts.
- Groups stay at the bottom of the non-topmost z-order; Peek remains the exception.
- Persistent folder-size cache with incremental nested updates.
- About now credits Todd Riggins and links ExoDev.Com, GitHub, and the Desktop Secretary home page.
- Documentation and About links raise the existing browser window before opening the target.
- Existing default-browser windows are found by executable and restored before the URL is handed off.

## 🔗 Repository map

| Repository | Purpose |
|---|---|
| **[desktop-secretary](https://github.com/ToddRiggins/desktop-secretary)** | Source code, issues, development |
| **[desktop-secretary-releases](https://github.com/ToddRiggins/desktop-secretary-releases)** | This repository: installers, release notes, public update feed |
| **[Source releases page](https://github.com/ToddRiggins/desktop-secretary/releases)** | Source-tagged releases and source archives |
| **[Manual](https://github.com/ToddRiggins/desktop-secretary/blob/main/docs/manual.html)** | Full usage guide |

## 🔄 How the update feed works

Desktop Secretary checks this repository automatically two seconds after
startup, and whenever **Check for updates…** is chosen:

```text
GET https://api.github.com/repos/ToddRiggins/desktop-secretary-releases/releases/latest
```

It compares the latest release tag with the running version, falling back to the releases list if needed. When a newer
version exists, the app offers **Download / Cancel**,
shows download progress, verifies the installer with SHA-256, and then offers to
launch it. Automatic checks are cached for 24 hours. When up to date or offline,
the startup check stays silent.

No account, token, or authentication is needed: this repository is public
specifically so the updater can read the feed.

## 📚 Versions

| Version | Installer |
|---|---|
| 0.6.29 | [Download page](https://toddriggins.github.io/desktop-secretary-releases/) |
| 0.6.28 | [Release notes](https://github.com/ToddRiggins/desktop-secretary-releases/releases/tag/v0.6.28) |
| 0.6.26 | [Release notes](https://github.com/ToddRiggins/desktop-secretary-releases/releases/tag/v0.6.26) |
| 0.6.25 | [Release notes](https://github.com/ToddRiggins/desktop-secretary-releases/releases/tag/v0.6.25) |
| 0.6.24 | [Release notes](https://github.com/ToddRiggins/desktop-secretary-releases/releases/tag/v0.6.24) |
| 0.6.23 | [Release notes](https://github.com/ToddRiggins/desktop-secretary-releases/releases/tag/v0.6.23) |

## 🗃️ What the installer does

- Installs `DesktopSecretary.exe`, the manual, README, and license under
  `%LOCALAPPDATA%\Programs\Desktop Secretary`.
- Adds a Start-menu shortcut and an optional desktop shortcut.
- Optionally starts the app with Windows.
- Adds an uninstaller under **Settings → Apps → Installed apps**.
- The uninstaller removes the app but **does not delete grouped files** under
  `%LOCALAPPDATA%\Desktop Secretary\Groups`.

## 📄 License

MIT. The application source and full license are in the
[source repository](https://github.com/ToddRiggins/desktop-secretary).
