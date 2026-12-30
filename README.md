# SnapFusion 下载

Windows x64 本地截图、标注和贴图工具。

## 1.0.2-ux.22 预览版

修复了使用马赛克、编号和荧光笔时整个截图选区短暂闪灰的问题。

| 选择 | 适用场景 |
| --- | --- |
| [安装版 EXE · 106.28 MiB](https://github.com/zhang-junxiong/SnapFusion-Releases/releases/download/v1.0.2-ux.22/SnapFusion-1.0.2-ux.22-win-x64-setup.exe) | 推荐日常使用，自带运行时 |
| [完整离线版 ZIP · 148.57 MiB](https://github.com/zhang-junxiong/SnapFusion-Releases/releases/download/v1.0.2-ux.22/SnapFusion-1.0.2-ux.22-win-x64.zip) | 便携使用或离线测试机，自带运行时 |
| [轻量版 ZIP · 16.14 MiB](https://github.com/zhang-junxiong/SnapFusion-Releases/releases/download/v1.0.2-ux.22/SnapFusion-1.0.2-ux.22-win-x64-lite.zip) | 需要 .NET 10 Desktop Runtime x64，包含本地 OCR 模型 |

**本版未做 Windows 代码签名。** 请从 [GitHub 发布页](https://github.com/zhang-junxiong/SnapFusion-Releases/releases/tag/v1.0.2-ux.22) 下载，核对 [SHA256SUMS](https://github.com/zhang-junxiong/SnapFusion-Releases/releases/download/v1.0.2-ux.22/SHA256SUMS)。Windows 可能提示未知发布者。

[版本说明与已知限制](https://github.com/zhang-junxiong/SnapFusion-Releases/releases/tag/v1.0.2-ux.22) · [使用指南](https://github.com/zhang-junxiong/SnapFusion/blob/f7938491c1141872af70bbd8f8cfd3b2400fabc1/docs/PUBLIC_USER_GUIDE.md) · [对应源码](https://github.com/zhang-junxiong/SnapFusion/tree/f7938491c1141872af70bbd8f8cfd3b2400fabc1) · [所有版本](https://github.com/zhang-junxiong/SnapFusion-Releases/releases)

## 首次使用

- 安装版双击 EXE，按提示安装。ZIP 请完整解压到新目录，再运行 `SnapFusion.exe`。保留 `worker`、`recorder` 及其他配套文件。
- 框选松手后可以直接标注、复制、保存或贴图。F2 选择控件，Ctrl+F2 按冻结画面细选。工作台可以暂存多张草稿，退出前请保存。
- 从「工具箱 → 截图工作流」进入错误码识别、测试取证、缺陷对比或隐私分享。分享前请检查识别文字、前后图和遮盖范围。
- 「偏好设置 → 外观」可切换简体中文、繁體中文或 English。保存后重启应用生效。

## 从旧版更新

- **ux.8 及以上**　在「软件更新」勾选「包含预览版本」，点击「检查更新」，再点「更新并重启」。更新前请结束录制并保存编辑内容。
- **ux.21**　可自动下载约 2.12 MiB 的增量文件并还原完整 ZIP，无法使用时改为完整下载。无需手动解压或运行 `.sfd` 文件。轻量版通过应用内更新会切换为完整离线版。
- **ux.7 及更早版本**　先运行 [ux.8 一次性升级器](https://github.com/zhang-junxiong/SnapFusion-Releases/releases/download/v1.0.2-ux.8/SnapFusion-1.0.2-ux.8-win-x64-upgrade.exe)，确认旧程序位置并从托盘退出旧版，再通过应用内更新升级。
- 手动更换版本前请从托盘退出旧版。用户数据默认位于 `%LOCALAPPDATA%\SnapFusion`。

## 隐私与兼容性

截图、标注和离线 OCR 在本机处理。AI 翻译支持 OpenAI、本机 Ollama 和 LM Studio，确认后才发送所选文字。使用其他 OpenAI 截图任务时，可在发送前核对图片与文字。敏感模式下禁用 AI。检查更新和下载时会访问 GitHub。

[本地 CLI 和 MCP](https://github.com/zhang-junxiong/SnapFusion/blob/f7938491c1141872af70bbd8f8cfd3b2400fabc1/docs/LOCAL_AUTOMATION.md) 默认关闭。仅授权可信程序和专用文件夹。桌面请求另行授权，每次预览后确认是否保存。调用程序能接收识别结果，请留意它自己的数据使用方式。

本次在 Windows 11 单屏环境验证。Windows 10、多屏混合 DPI、HDR 和远程桌面仍需进一步验证。

## 完整性与许可

可用 PowerShell `Get-FileHash -LiteralPath '文件路径' -Algorithm SHA256` 核对下载文件。摘要只说明文件内容是否一致。详见[发布清单](https://github.com/zhang-junxiong/SnapFusion-Releases/releases/download/v1.0.2-ux.22/SnapFusion-1.0.2-ux.22-win-x64.release.json)、[组件清单](https://github.com/zhang-junxiong/SnapFusion-Releases/releases/download/v1.0.2-ux.22/SnapFusion-1.0.2-ux.22-win-x64.spdx.json)和[校验说明](https://github.com/zhang-junxiong/SnapFusion/blob/f7938491c1141872af70bbd8f8cfd3b2400fabc1/docs/WINDOWS_RELEASE_INTEGRITY.md)。

项目尚未指定开源许可证，公开二进制不表示开放源码许可。第三方组件与模型按各自许可证分发，许可文件随程序包保留。
