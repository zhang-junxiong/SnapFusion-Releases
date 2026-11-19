# SnapFusion 下载

Windows x64 本地截图、标注和贴图工具。

**[前往 Releases 下载](https://github.com/zhang-junxiong/SnapFusion-Releases/releases)**

此仓库仅分发程序包与使用说明，源代码保留在私有仓库中。当前提供预览版本；请查看各版本说明中的验证范围和已知限制。

## 使用

1. 在 Release 的 **Assets** 中下载 `SnapFusion-<版本>-win-x64.zip`，不要下载 GitHub 自动生成的 “Source code” 压缩包。
2. 完整解压到新文件夹，运行 `SnapFusion.exe`；保留所有配套目录和模型文件。
3. 拖选截图区域后直接标注、复制、保存或贴图。录制在独立的“屏幕录制”页面。
4. 后续可在软件的“软件更新”页面检查并下载新包。预览版本请勾选“包含预览版本”；下载校验完成后退出旧版，解压运行新版。

程序包自带 .NET 运行时。用户数据默认位于 `%LOCALAPPDATA%\SnapFusion`，不会因换用新程序目录而被删除。

## 隐私与兼容性

截图、标注、OCR 等操作在本地运行，不上传屏幕、OCR 或剪贴板内容。检查更新和下载只在用户主动点击时访问 GitHub。Windows 11 本机已执行开发验证，Windows 10、多屏/混合 DPI、HDR 和 RDP 等环境仍需进一步验证。

## 完整性与许可

Release 附带 `.sha256` 文件，可用 PowerShell `Get-FileHash <ZIP路径> -Algorithm SHA256` 核对。哈希验证不等同代码签名。

项目尚未指定开源许可证，公开二进制不表示开放源码许可。第三方组件与模型按各自许可证分发，许可文件随程序包保留。
