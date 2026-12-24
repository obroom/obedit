<p align="center">
  <img src="assets/logo.svg" width="96" alt="ObEdit logo">
</p>

<h1 align="center">ObEdit</h1>

<p align="center">
  One better editor: light, instant, smooth.
</p>

<p align="center">
  <b>English</b> · <a href="README.zh-CN.md">简体中文</a> ·
  <a href="https://obedit.obroom.com">Website</a> ·
  <a href="https://github.com/obroom/obedit/releases">Download</a>
</p>

---

## Highlights

- **Huge files open at once** — a 100 GB log shows its first screen in about 0.03 s and takes under 60 MB of memory once read (measured on Windows).
- **Preview** PDF, images, video, Office files, Markdown and JSON.
- **Hex view and edit**, in the same tab.
- **Follow a log** like `tail -f`; files changed elsewhere reload by themselves.
- **Compare** with a tab, the clipboard or a file, both sides editable.
- **Regex find and replace** across tabs, column mode and multiple carets.
- **JSON** format, minify and JSONPath query; math expressions; Base64.
- **Workspace** of one folder or several: file tree, go to file, find in folder.
- **Files on servers** over SSH: open and save `server:/path` with nothing installed there. Set up once from the menu, `obedit <file>` typed in the built-in terminal's ssh session opens it here.
- **Two sides** and a **terminal** (PowerShell, cmd, WSL on Windows; your shell on macOS and Linux).
- Unsaved text survives restarts. 28 encodings, 28 languages highlighted.
- Interface in English and Simplified Chinese, 24 more languages to download from the menu.

## Download

Get the latest build from **[Releases](https://github.com/obroom/obedit/releases)**.

- Windows 10 / 11, x64: `obedit-v<version>-windows-x64.zip`. Unzip and run `obedit.exe`, one 4.3 MB file; nothing to install.
- macOS 13 or later, Apple silicon and Intel: `ObEdit-<version>-universal.dmg`. Open it and drag ObEdit into Applications. Signed, and notarized by Apple.
- Linux, x86_64 and arm64, on GTK 4 and WebKitGTK 6 (Ubuntu 24.04+, Debian 13, Fedora, Arch…):
  - `.deb`: `sudo apt install ./obedit_<version>-1_amd64.deb`, then run `obedit`.
  - `.tar.gz`: unpack anywhere and run `obedit`.

| Platform | Status |
|---|---|
| Windows | Available |
| Linux | Available |
| macOS | Available |

## Feedback

Bug reports and feature requests: [Issues](https://github.com/obroom/obedit/issues).

This repository holds releases and documentation; the source code is not published here.

## License

ObEdit is proprietary software; see [LICENSE](LICENSE).
