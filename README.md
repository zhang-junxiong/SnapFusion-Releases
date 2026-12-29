# SnapFusion 下载

Windows x64 本地截图、标注和贴图工具。

**Windows x64 预览版 1.0.2-ux.20**

[下载安装版（EXE，推荐）](https://github.com/zhang-junxiong/SnapFusion-Releases/releases/download/v1.0.2-ux.20/SnapFusion-1.0.2-ux.20-win-x64-setup.exe) · [下载便携版（ZIP）](https://github.com/zhang-junxiong/SnapFusion-Releases/releases/download/v1.0.2-ux.20/SnapFusion-1.0.2-ux.20-win-x64.zip) · [查看所有版本](https://github.com/zhang-junxiong/SnapFusion-Releases/releases)

这里提供程序包与使用说明，源代码见 [SnapFusion](https://github.com/zhang-junxiong/SnapFusion)。本版修复扩选时可能跳回原位的问题，支持滚轮切换选区、精确尺寸、框选提字、划词高亮、原贴图更新、双语翻译和双向长截图。详见[本版说明与已知限制](https://github.com/zhang-junxiong/SnapFusion-Releases/releases/tag/v1.0.2-ux.20)。

## 首次使用

安装版双击下载的 EXE，按提示安装。便携版请将 ZIP 完整解压到新文件夹，再运行 `SnapFusion.exe`。拖选截图区域后即可标注、复制、保存或贴图。录屏可从「屏幕录制」进入。

## 从旧版更新

- **1.0.2-ux.8 及以上**　打开「软件更新」，勾选「包含预览版本」，点击「检查更新」，发现新版后点击「更新并重启」。如果正在录制，请先结束录制。
- **增量更新**　从 ux.19 升级到 ux.20 仍会下载完整包。ux.20 客户端以后可自动使用匹配的增量，失败时回退完整包。请勿手动运行或解压 `.sfd` 文件。
- **1.0.2-ux.7 及更早版本**　先运行 [ux.8 一次性升级器](https://github.com/zhang-junxiong/SnapFusion-Releases/releases/download/v1.0.2-ux.8/SnapFusion-1.0.2-ux.8-win-x64-upgrade.exe)，确认旧程序位置，按提示从托盘退出。升级到 ux.8 后，再按上一步更新。

程序包自带 .NET 运行时。用户数据默认位于 `%LOCALAPPDATA%\SnapFusion`，不会因换用新程序目录而被删除。

## 隐私与兼容性

截图、标注和本地 OCR 均在本机完成。AI 翻译支持 OpenAI、本机 Ollama 和 LM Studio，确认后只发送所选文字。使用其他 OpenAI 截图任务时可在发送前核对图片与文字。手动检查更新和下载更新包时会访问 GitHub。Windows 11 本机已执行开发验证，Windows 10、多屏/混合 DPI、HDR 和 RDP 等环境仍需进一步验证。

## 完整性与许可

Release 附带 `.sha256` 文件，可用 PowerShell `Get-FileHash <下载文件路径> -Algorithm SHA256` 核对。哈希验证不等同代码签名。

项目尚未指定开源许可证，公开二进制不表示开放源码许可。第三方组件与模型按各自许可证分发，许可文件随程序包保留。
