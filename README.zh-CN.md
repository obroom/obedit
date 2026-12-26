<p align="center">
  <img src="assets/logo.svg" width="96" alt="ObEdit logo">
</p>

<h1 align="center">ObEdit</h1>

<p align="center">
  更好用的编辑器：轻巧、秒开、流畅。
</p>

<p align="center">
  <a href="README.md">English</a> · <b>简体中文</b> ·
  <a href="https://obedit.obroom.com">官网</a> ·
  <a href="https://github.com/obroom/obedit/releases">下载</a>
</p>

---

## 亮点

- **大文件秒开**：100 GB 日志约 0.03 秒出首屏，读完只占不到 60 MB 内存（Windows 实测）。
- **预览** PDF、图片、音视频、Office、Markdown、JSON。
- **十六进制查看和编辑**，就在同一个标签里。
- **跟随日志**，像 `tail -f`；文件被别处改了自动重新载入。
- **文本对比**：与标签页、剪贴板或文件，两边都能改。
- **正则查找替换**，可跨标签；列选择、多光标。
- **JSON** 格式化、压缩、JSONPath 查询；数学表达式计算；Base64。
- **工作区**可放一个或多个文件夹：文件树、转到文件、在文件夹中查找。
- **服务器上的文件**：通过 SSH 打开和保存 `服务器:/路径`，服务器上不用装任何东西。在菜单里设置一次后，在内置终端的 ssh 里输入 `obedit <文件>`，就会在本机打开。
- **左右两栏**和**终端**（Windows 上是 PowerShell、cmd、WSL；macOS 和 Linux 上是系统的 shell）。
- 未保存的内容重启不丢。28 种编码，28 种语言语法高亮。
- 界面自带英文和简体中文，另有 24 种语言可在菜单里下载。

## 下载

最新版在 **[Releases](https://github.com/obroom/obedit/releases)**。

- Windows 10 / 11，x64：`obedit-v<版本>-windows-x64.zip`。解压后运行 `obedit.exe`，只有一个 4.2 MB 的文件，不用安装。
- macOS 13 或更新，Apple 芯片和 Intel 都支持：`ObEdit-<版本>-universal.dmg`。打开后把 ObEdit 拖进“应用程序”。已由 Apple 公证。
- Linux，x86_64 和 arm64，需要 GTK 4 和 WebKitGTK 6（Ubuntu 24.04+、Debian 13、Fedora、Arch…）：
  - `.deb`：`sudo apt install ./obedit_<版本>-1_amd64.deb`，然后运行 `obedit`。
  - `.tar.gz`：解压到任意位置，运行 `obedit`。

| 平台 | 状态 |
|---|---|
| Windows | 已发布 |
| Linux | 已发布 |
| macOS | 已发布 |

## 反馈

问题和建议请提 [Issues](https://github.com/obroom/obedit/issues)。

本仓库只放发布包和文档，源代码不在这里公开。

## 许可

ObEdit 是闭源软件，见 [LICENSE](LICENSE)。
