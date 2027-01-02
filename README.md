<div align="center">

<img src="docs/assets/banner-alive-1500x500.webp" alt="PortalTab" width="100%" />

<h3>Stay signed in to all your accounts, side by side, in one light Windows app.</h3>

<p>Free for Windows 10 and 11. Sleeping accounts use 0 MB.</p>

<p>
  <a href="https://github.com/itsalielo/PortalTab/releases/latest/download/PortalTab.exe"><b>Download</b></a> &nbsp;·&nbsp;
  <a href="#what-it-does"><b>What it does</b></a> &nbsp;·&nbsp;
  <a href="https://itsalielo.github.io/PortalTab/"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="#where-your-data-is-kept"><b>Your data</b></a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md"><b>Changelog</b></a>
</p>

</div>

<br />

<p align="center">
  <img src="docs/assets/app-preview.png" alt="PortalTab with ten accounts in three workspaces. Discord and Slack are open side by side." width="100%" />
</p>
<p align="center"><sub>PortalTab with sample accounts, showing the public pages of Discord and Slack.</sub></p>

---

## What it does

PortalTab is for anyone with several accounts on the same sites: two Gmails, three Instagrams, work and personal Discord. Each account keeps its own sign-in, so you never log out to switch.

- **Tell accounts apart.** Each new account on the same site gets its own color. Group them in colored workspaces, or open two side by side with `Ctrl+\`.
- **Use little memory.** Accounts you leave pause after 3 minutes and close completely after 15, down to **0 MB**. They stay signed in. You choose how many stay awake, from 1 to 6.
- **Keep your tools close.** One bar above every account holds Voice, Shelf, Clipboard, Folders and Notes.
- **Set each account up its own way.** Each one can have its own HTTP or SOCKS5 proxy, user agent, custom CSS, site permissions, zoom and mute. Add your own blocked domains, and open developer tools on any account.
- **Lock it.** `Ctrl+Shift+L` locks the window with your PIN.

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

For **Windows 10 and 11**, 64-bit. There is no installer: the download is the app.

1. Download [**PortalTab.exe**](https://github.com/itsalielo/PortalTab/releases/latest/download/PortalTab.exe).
2. Put it in a folder of its own, such as Documents. It keeps its data beside it.
3. Open it and press **+** to add your first account.

PortalTab needs Microsoft's WebView2. Windows 11 already has it, and so do most Windows 10 PCs. If yours does not, [get it free from Microsoft](https://developer.microsoft.com/microsoft-edge/webview2/).

<details>
<summary><b>Install from Command Prompt instead</b></summary>

This line downloads the same file into your user folder and opens it:

```cmd
mkdir "%LOCALAPPDATA%\PortalTab" 2>nul && curl -fSL https://github.com/itsalielo/PortalTab/releases/latest/download/PortalTab.exe -o "%LOCALAPPDATA%\PortalTab\PortalTab.exe" && start "" "%LOCALAPPDATA%\PortalTab\PortalTab.exe"
```

</details>

> [!NOTE]
> **If Windows shows "Windows protected your PC"**
>
> PortalTab is not code-signed yet, so Windows does not recognize it. Check that you downloaded it from this page, then choose **More info** and **Run anyway**. To check the file first, compare it with `SHA256SUMS.txt` in the [release](https://github.com/itsalielo/PortalTab/releases/latest) or read its [VirusTotal report for v5.2.0](https://www.virustotal.com/gui/file/02f0111263c7eb33a05980273ef55843d1dca9a59092ac1a0eb07f5643fa65e5).

**To update,** close PortalTab and replace `PortalTab.exe`. Your `PortalTab-data` folder is not touched.

---

## Where your data is kept

PortalTab has no account, no server and no analytics. Everything it saves is in `PortalTab-data`, next to the app.

| | |
|---|---|
| **Logins** | You sign in on the real website, inside Microsoft's WebView2. Each account has a separate profile with its own cookies. PortalTab never asks for your passwords. |
| **PIN** | Saved as a salted hash, not as the number itself. It locks the window and hides notification previews. It does not encrypt the folder. |
| **Voice API key** | Only needed for cloud dictation. Saved as plain text in `PortalTab-data` and sent only to the voice service you enter. Offline dictation needs no key and keeps your voice on the PC. |
| **Backups** | Hold your settings, notes and any API key. You choose whether to include your sign-ins. Keep the file as private as your passwords. |
| **What goes online** | The sites you open, cloud dictation if you turn it on, voice models when you agree to download one, and an optional daily check to GitHub for the latest version (off by default). |

---

## More

- [**Website**](https://itsalielo.github.io/PortalTab/): landing page, guide, and quick download.
- [**Changelog**](CHANGELOG.md): every release since v1.0.
- [**Report a bug**](https://github.com/itsalielo/PortalTab/issues/new/choose): found an issue or have an idea?
- [**License**](LICENSE): free to use for Windows.

## Open source notice

Voice runs on [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) and [ONNX Runtime](https://github.com/microsoft/onnxruntime), with NVIDIA's [Parakeet](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) and Moonshine AI's [Moonshine](https://github.com/moonshine-ai/moonshine) models. Thank you to everyone who made them. All credits and licenses are in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

---

<p align="center"><sub>Designed by <a href="https://alielo.com"><b>Ali El Otmani</b></a>, built with Opus and Neon</sub></p>
