# SkyCamera · 光遇相机

光遇相机 Windows x64 版本的公开下载与增量更新仓库。程序源码在独立的私有仓库维护，这里提供发行附件、更新清单及使用说明。

## 下载与启动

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
