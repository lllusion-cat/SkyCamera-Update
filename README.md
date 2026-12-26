# SkyCamera · 光遇相机

光遇相机 Windows x64 版本的公开下载与增量更新仓库。程序源码在独立的私有仓库维护，这里提供发行附件、更新清单及使用说明。

## 1.0.0.0 功能概览

1.0 正式版保留相机增强、画面表现、照片修复、运镜、RIFE 视频后处理与动作优化，增加分镜工作区和多账号机位监视，改进跟随拍摄平滑及界面布局。摄影棚、场景构建和衣橱快换已彻底移除，已有个人预设保留。发布前将更新依赖的 SignalR.Client、Client.Core、Common、Protocols.Json 更新到修复版本 10.0.13。

本阶段更新包含演员 UID 名单与昵称／星标、两套三维预览独立显示、运镜撤销重做、自定义快捷键、离线 AI 照片修复、ReShade 画质调优与拍摄联动。开屏和注入前共用 19 组只读接口检测，失败显示对应接口原因。

视频后处理仅使用 RIFE 插帧，保持原视频分辨率，默认 2× / 512 分块，保留全部原音轨。随包提供模型、FFmpeg 和 .NET 运行环境；DirectML 按实际块尺寸预热并验证 GPU 算子，硬件编码通过试编码后使用，失败明确回退软件编码。DLSS5 与 BasicVSR++ 已移除，AI 照片修复保留；ReShade 提供七个预设并修复原生录像联动。现有用户可直接更新到 1.0.0.0。

显卡、分块大小、原片帧率和插帧倍数都会影响耗时，不保证实时处理。NVIDIA NVENC 已实测，Intel Quick Sync / AMD AMF 仍需对应设备验证。

## 下载与启动

**[下载 1.0 完整程序包 · SkyCamera-1.0.0.0-win-x64.zip](https://github.com/lllusion-cat/SkyCamera-Update/releases/download/v1.0.0.0/SkyCamera-1.0.0.0-win-x64.zip)**

完整解压后运行根目录 `SkyCamera.exe`。这是 Windows x64 自包含程序包，包含运行环境、产品模块、模型和 FFmpeg。

1. 打开 **[最新版本下载页](https://github.com/lllusion-cat/SkyCamera-Update/releases/latest)**。
2. 在 Assets 中选择 **`SkyCamera-<版本号>-win-x64.zip` 完整安装包**。
3. 将 ZIP 中的所有文件解压到同一个目录，运行 `SkyCamera.exe`。请保留解压后的目录结构。

已有版本可在程序设置中点击“检查更新”，发现新版本后点击“下载并安装”。

自 `0.8.10.0` 起，更新设置隐藏版本清单地址与备用路线，后台并行检查默认四条路线，并在下载前自动测速择优；路线失败时自动切换，无需手动选择。

支持跨版本直接升级到最新版：只比较本地与目标版本的文件，下载变化文件，不会依次下载中间版本的更新 ZIP。

## 为什么附件里有很多 `.bin`？

程序采用文件级增量更新：`version.json` 列出目标版本的文件路径、大小、SHA-256 和下载地址；`file-<SHA256>.bin` 保存对应文件的内容。客户端检查本地文件后，只下载发生变化、缺失或校验不符的文件。

**普通用户只需下载完整安装 ZIP，无需手动下载 `.bin`。** 这些附件供自动更新使用，删除会使现有客户端的增量更新失败。GitHub 自动生成的 `Source code` 压缩包也不是程序安装包。

更多安装、在线更新、离线更新及附件说明见 **[中文介绍](中文介绍.md)**。

更新清单固定入口：[version.json](https://github.com/lllusion-cat/SkyCamera-Update/releases/latest/download/version.json)。清单托管于公开 Release 附件中。
