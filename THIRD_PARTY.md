# 第三方组件与许可

[返回 GAnchor Reader](README.md)

以下列出首版候选包中主要的第三方组件及声明位置。具体版本、适用许可、对应源码和构建材料的获取方式将随各版[发布说明](https://github.com/gloamir/GAnchor-Reader/releases)提供。目前没有公开发布的二进制文件。

## 在哪里查找声明

Windows 路径从安装目录算起。Linux 路径从 AppImage 内的应用根目录算起。

| 平台 | 组件 | 包内文件 |
| --- | --- | --- |
| 两平台 | Node.js 及其随附组件 | `lib/NODE-LICENSE` |
| 两平台 | Flutter、Dart、ICU 和插件 | `data/flutter_assets/NOTICES.Z`（压缩文本） |
| 两平台 | Material Icons 字体 | `lib/MaterialIcons-NOTICE.txt` |
| Linux | AppImage 运行时及其依赖 | `AppImage-LICENSE`、`AppImage-NOTICES.txt` |
| Windows | libmpv、FFmpeg 及静态依赖 | `licenses/NOTICE.txt`、`licenses/mpv-LICENSE.LGPL`、`licenses/LGPL-3.0.txt`、`licenses/GPL-3.0.txt`、`licenses/FFmpeg-configure.txt`、`licenses/mpv-build.json` |
| Windows | ANGLE 图形库 | `licenses/ANGLE.txt`、`licenses/ANGLE-NOTICES.txt` 和 [ANGLE 补充声明](ANGLE-SUPPLEMENT.txt) |

## 组件来源

- Linux 从 [AppImage 运行时源码](https://github.com/AppImage/type2-runtime/tree/fedfad51acc2860b2916a1eef32ba4a500ff31ef)自行构建启动器，并调用系统安装的 GTK、libmpv 和 libepoxy。
- Windows 主程序和插件使用系统中安装的 [Microsoft Visual C++ v14 X64 运行库](https://learn.microsoft.com/zh-cn/cpp/windows/latest-supported-vc-redist)。阅读器安装包不包含微软运行库安装程序。若向导提示需要补装，只有在你同意后才会从微软下载，并在验证文件摘要和微软签名后请求管理员授权。
- Windows 动态加载由 GAnchor 从 [mpv 0.42.0 源码](https://github.com/mpv-player/mpv/tree/v0.42.0)构建的精简播放库，其中包含 [FFmpeg](https://github.com/FFmpeg/FFmpeg/tree/baa68e68b34e2de912eb7e94342cebd2545f05ed)。播放库采用 LGPLv3，可在关闭阅读器并备份原文件后，将安装目录中的 `libmpv-2.dll` 替换为兼容的 Windows x64 版本。图形组件使用 [ANGLE](https://github.com/google/angle/tree/2693b03eba82a424a19febaacaab4115a45b7682)。
- 两个平台都使用 [Flutter](https://flutter.dev/) 和 [Node.js](https://nodejs.org/)。阅读器使用的 [Material Icons](https://developers.google.com/fonts/docs/material_icons) 字体经过裁剪，只保留应用用到的图标。

## 获取构建材料

发布后，在同一版 Assets 中选择 `GAnchor-Reader-X.Y.Z-buildN-third-party-sources.zip`，按[验签说明](VERIFY.md)核对文件后解压。阅读根目录的 `README.md` 了解播放库重建、DLL 替换及 Linux 运行时重新链接步骤。各版本的具体材料和适用范围见该版发布说明。
