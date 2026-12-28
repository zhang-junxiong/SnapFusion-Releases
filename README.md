# SnapFusion 下载

Windows x64 本地截图、标注和贴图工具。

**Windows x64 预览版 1.0.2-ux.19**

[下载安装版（EXE，推荐）](https://github.com/zhang-junxiong/SnapFusion-Releases/releases/download/v1.0.2-ux.19/SnapFusion-1.0.2-ux.19-win-x64-setup.exe) · [下载便携版（ZIP）](https://github.com/zhang-junxiong/SnapFusion-Releases/releases/download/v1.0.2-ux.19/SnapFusion-1.0.2-ux.19-win-x64.zip) · [查看所有版本](https://github.com/zhang-junxiong/SnapFusion-Releases/releases)

这里提供程序包与使用说明，源代码见 [SnapFusion](https://github.com/zhang-junxiong/SnapFusion)。本版改善截图响应和历史保存，新增批量导出、长图分段识别、AI 发送前核对和 3 秒试录。详见[本版说明与已知限制](https://github.com/zhang-junxiong/SnapFusion-Releases/releases/tag/v1.0.2-ux.19)。

## 首次使用

安装版双击下载的 EXE，按提示安装。便携版请将 ZIP 完整解压到新文件夹，再运行 `SnapFusion.exe`。拖选截图区域后即可标注、复制、保存或贴图。录屏可从「屏幕录制」进入。

## 从旧版更新

- **1.0.2-ux.8 及以上**　打开「软件更新」，勾选「包含预览版本」，点击「检查更新」，发现新版后点击「更新并重启」。如果正在录制，请先结束录制。
- **1.0.2-ux.7 及更早版本**　先运行 [ux.8 一次性升级器](https://github.com/zhang-junxiong/SnapFusion-Releases/releases/download/v1.0.2-ux.8/SnapFusion-1.0.2-ux.8-win-x64-upgrade.exe)，确认旧程序位置，按提示从托盘退出。升级到 ux.8 后，再按上一步更新。

程序包自带 .NET 运行时。用户数据默认位于 `%LOCALAPPDATA%\SnapFusion`，不会因换用新程序目录而被删除。

## 隐私与兼容性

截图、标注和本地 OCR 均在本机完成。如果使用可选的 OpenAI 截图助手，可以在发送前核对所选内容。手动检查更新和下载更新包时会访问 GitHub。Windows 11 本机已执行开发验证，Windows 10、多屏/混合 DPI、HDR 和 RDP 等环境仍需进一步验证。

## 完整性与许可

Release 附带 `.sha256` 文件，可用 PowerShell `Get-FileHash <下载文件路径> -Algorithm SHA256` 核对。哈希验证不等同代码签名。

项目尚未指定开源许可证，公开二进制不表示开放源码许可。第三方组件与模型按各自许可证分发，许可文件随程序包保留。
