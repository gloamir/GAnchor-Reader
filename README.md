# GAnchor Reader · 将刻永久阅读器

GAnchor Reader 是一款适用于 Windows 和 Linux 的桌面阅读器。你可以用永久链接或快照 ID 打开帖子，核验签名和附件，把需要离线阅读的内容保存到本机。

请在任一将刻永久站分站展开「桌面阅读器下载与验签」，核对下载版本、发布公钥、公钥指纹和清单摘要。

[查看版本发布页](https://github.com/gloamir/GAnchor-Reader/releases) · [验证安装包](VERIFY.md) · [第三方组件](THIRD_PARTY.md)

## 如何下载

如果发布页没有与公告对应的版本，请暂停安装。

从同一个版本的 **Assets** 下载适合你系统的文件，以及 `SHA256SUMS` 和 `SHA256SUMS.sig`。将这三个文件放在一个新目录中，按[验签步骤](VERIFY.md)确认版本和文件内容，再安装或运行。

| 系统 | 选择文件名以此结尾的附件 | 运行方式 |
| --- | --- | --- |
| Windows 11 x64 | `-windows-x64-setup.exe` | 需要 Visual C++ v14 x64 运行库。安装到当前用户，在开始菜单打开 `GAnchor reader`。 |
| Linux x86_64 | `-linux-x64.AppImage` | 系统需有 GTK 3、libmpv 和 libepoxy。添加执行权限后打开。 |

普通安装只需上表中的一份安装包和两个校验文件。需要重建第三方组件时，可在同一版 Assets 中另行下载以 `-third-party-sources.zip` 结尾的附件。GitHub 自动生成的 **Source code** 归档只包含本分发仓库的文件。

**Windows 安装**　如果安装向导提示缺少运行库或版本过旧，可以选择从微软下载约 18 MiB 的运行库。确认系统授权窗口中的发布者为 Microsoft Corporation 后再继续。运行库供整台电脑使用。若不方便联网或没有管理员权限，请先联系管理员安装运行库。

**Windows 启动时提示缺少 DLL**　如果提示缺少 `MSVCP140.dll`、`VCRUNTIME140.dll` 或 `VCRUNTIME140_1.dll`，请从[微软官方下载页](https://learn.microsoft.com/zh-cn/cpp/windows/latest-supported-vc-redist)选择最新受支持的 **Visual C++ v14 X64**，安装或修复后重新打开阅读器。运行库由微软单独提供，安装时可能需要管理员协助。请勿从第三方网站下载单个 DLL。

## 离线阅读

- **收藏**方便再次找到帖子。需要离线阅读时，请打开帖子并选择「保存到本机」，再从「已保存」中打开检查。
- **离线阅读仍需有效的本机审核清单**。如果清单过期，请联网更新后再试。
- **阅读缓存**可能被自动清理。重要内容可导出为资料包，另行备份。
- **本机资料**包括收藏、帖子和缓存，均未加密。Windows 播放媒体时可能写入临时文件，卸载阅读器后仍会保留资料库和缓存。共用电脑时请注意个人隐私。
