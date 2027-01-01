<div align="center">

<img src="docs/assets/banner-alive-1500x500.webp" alt="PortalTab" width="100%" />

<h3>Run all your accounts side by side in one lightweight, optimized Windows app.</h3>

<p>Free for Windows 10 &amp; 11. Asleep accounts drop to 0 MB.</p>

<p>
  <a href="https://itsalielo.github.io/PortalTab/"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="#install"><b>Install</b></a> &nbsp;·&nbsp;
  <a href="#what-it-does"><b>What it does</b></a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md"><b>Changelog</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/itsalielo/PortalTab/issues"><b>Issues</b></a>
</p>

</div>

<br />

<p align="center">
  <img src="docs/assets/app-preview.png" alt="PortalTab desktop app showing workspaces, awake and sleeping accounts, and the top-bar memory strip" width="100%" />
</p>

---

## What it does

PortalTab is built for anyone juggling multiple accounts: several Discord accounts, brand X and Instagram feeds, work Gmail, GitHub, AI tools, and whatever else you use every day. Every account stays signed in inside its own isolated space, so you never log out and log back in again, unless the login token expires on its own.

When you switch away, PortalTab puts inactive accounts to sleep so they drop to **0 MB** instead of sitting open in the background chewing through memory. You choose how many stay awake at once (1 to 6), and the top bar shows live memory usage at a glance: lit green while awake, warm amber when paused, dark when asleep.

Next to your accounts sits a quiet top bar with tools that actually stay out of the way:

- **Voice:** 1-click dictation straight into any chat box, running locally offline (or with your own API key).
- **Shelf:** stash files, links, or text and drag them straight into any open account.
- **Clipboard:** quick history of recent copies (long text can auto-convert into ready-to-drop files).
- **Folders:** one-click shortcuts to the folders you live in.
- **Notes:** universal scratchpad in the top bar, plus private per-account notes right in the sidebar.
- **Built for daily power use:** colored workspaces, compact docked rail (`Ctrl+B`), side-by-side Split View (`Ctrl+\`), 56 icons with Smart Fill, per-account mute/zoom/proxy/CSS, native site permissions, Windows notifications, and an optional PIN lock (`Ctrl+Shift+L`).

<br />

<table>
  <tr>
    <td width="50%"><img src="docs/assets/post-five-accounts.png" alt="Five accounts. One window." /></td>
    <td width="50%"><img src="docs/assets/post-0-mb.png" alt="0 MB while asleep" /></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/assets/post-awake-asleep.png" alt="Lit is awake. Dark is asleep." /></td>
    <td width="50%"><img src="docs/assets/post-tools.png" alt="Voice, Shelf, Clipboard, Folders, Notes" /></td>
  </tr>
</table>

---

## Install

Requires **Windows 10 or 11** (64-bit). Nothing extra to install, because WebView2 is already built into Windows.

### Option 1: Quick install via Command Prompt *(recommended)*

Open **Command Prompt** (`Win`, type `cmd`, press Enter) and paste this single line. It downloads PortalTab into your user folder and opens it right away:

```cmd
mkdir "%LOCALAPPDATA%\PortalTab" 2>nul && curl -fSL https://github.com/itsalielo/PortalTab/releases/latest/download/PortalTab.exe -o "%LOCALAPPDATA%\PortalTab\PortalTab.exe" && start "" "%LOCALAPPDATA%\PortalTab\PortalTab.exe"
```

### Option 2: Direct download

Grab **`PortalTab.exe`** from the [**Releases**](https://github.com/itsalielo/PortalTab/releases/latest) page, put it in any folder you like, and double-click to launch.

> [!NOTE]
> **Windows Defender SmartScreen popup ("Windows protected your PC")**
>
> PortalTab is a free indie app without a paid Windows code-signing certificate yet, so Windows may show a blue protection warning the first time you open it. If you see it, click **More info → Run anyway** (or install via Command Prompt above).
>
> You can inspect the [**VirusTotal scan report for `v5.1.6`**](https://www.virustotal.com/gui/file/acf613eaa1cf0ba1195e7ec5d3927b823cf0f3437c715ca5bfaa0da8431b6c51) (any Microsoft / Windows Defender flag there is a common machine-learning false positive simply because the app does not have a paid Windows code signature) or verify the binary locally using `SHA256SUMS.txt` included in every release.

### Opening & updating

- PortalTab is **fully portable**: your accounts, sessions, notes, Shelf, and settings live in a `PortalTab-data` folder right next to `PortalTab.exe`.
- Pin `PortalTab.exe` to your **taskbar** or **Start Menu** for one-click access.
- To **update**, close PortalTab and either re-run the install command or replace `PortalTab.exe` with the newest release. Your `PortalTab-data` folder is never touched.

---

## Links

- [**Website & Docs**](https://itsalielo.github.io/PortalTab/): landing page, documentation, and quick download.
- [**Latest Release**](https://github.com/itsalielo/PortalTab/releases/latest): download `PortalTab.exe` and `SHA256SUMS.txt`.
- [**Full Changelog**](CHANGELOG.md): detailed notes for every release from `v1.0` through `v5.1.6`.
- [**Report a Bug / Request a Feature**](https://github.com/itsalielo/PortalTab/issues/new/choose): found an issue or have an idea? Open an issue here.
- [**License**](LICENSE): freeware terms (free to use, closed-source).

---

<p align="center"><sub>Designed by <a href="https://alielo.com"><b>Ali El Otmani</b></a>, built with Opus and Neon · Freeware (All Rights Reserved)</sub></p>
