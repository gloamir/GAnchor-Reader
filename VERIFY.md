# 验证 GAnchor Reader 安装包

[返回下载说明](README.md)

**正式发布公钥和指纹尚未公布。** 首次发布后，请先通过独立于下载页的官方渠道确认版本号、发布公钥和 SHA-256 指纹。缺少任何一项时请暂停安装。旧版的有效签名也可能通过验证，因此请先确认你要安装的版本。

## 1. 核对发布公钥

准备支持 [`ssh-keygen -Y verify`](https://man.openbsd.org/ssh-keygen) 的 OpenSSH。在空目录中放入同一版的安装包、`SHA256SUMS` 和 `SHA256SUMS.sig`，不要改名或重新保存清单。将独立取得的 OpenSSH 公钥保存为 `reader.pub`，打开终端并进入该目录。

```sh
ssh-keygen -lf reader.pub -E sha256
```

逐字比对输出中以 `SHA256:` 开头的指纹。确认一致后，创建名为 `allowed_signers` 的纯文本文件，文件名不带扩展名。只写一行，先写 `ganchor-reader` 和一个空格，再粘贴刚核对过的整行公钥。行首应为 `ganchor-reader ssh-ed25519 `。请勿使用安装包附带的授权文件。

## 2. 验证清单签名和安装包

选择下面与你系统对应的一段命令，将 `X.Y.Z-buildN` 换成你独立确认的版本和构建号。命令只校验文件，不会启动安装程序。

若还下载了第三方源码 ZIP，请单独再运行一次相同的命令，将文件名中的 `-windows-x64-setup.exe` 或 `-linux-x64.AppImage` 改为 `-third-party-sources.zip`。保留完整的版本号和构建号。校验通过后再解压。

**请等到最后一行出现「验证通过」再继续。** 仅出现 `Good signature` 表示清单签名通过，安装包仍需与清单中的文件名和 SHA-256 一致。

### Windows PowerShell

```powershell
& {
  $ErrorActionPreference = 'Stop'
  $version = 'X.Y.Z-buildN'
  $file = "GAnchor-Reader-$version-windows-x64-setup.exe"
  cmd.exe /d /c "ssh-keygen -Y verify -f allowed_signers -I ganchor-reader -n ganchor-reader-release -s SHA256SUMS.sig < SHA256SUMS"
  if ($LASTEXITCODE -ne 0) { throw '签名验证失败' }
  $hash = (Get-FileHash -LiteralPath $file -Algorithm SHA256).Hash.ToLowerInvariant()
  $lines = Get-Content -LiteralPath SHA256SUMS -Encoding ascii
  if ($lines -cnotcontains "$hash  $file") { throw '文件名、版本或摘要不符' }
  "验证通过 $file"
}
```

清单的 OpenSSH 签名与 Windows 的程序代码签名相互独立。遇到未预期的系统警告时请停止安装，保留系统安全设置。

### Linux

```sh
(
  set -e
  version='X.Y.Z-buildN'
  file="GAnchor-Reader-$version-linux-x64.AppImage"
  ssh-keygen -Y verify -f allowed_signers -I ganchor-reader \
    -n ganchor-reader-release -s SHA256SUMS.sig < SHA256SUMS
  line=$(sha256sum -- "$file")
  grep -Fxq -- "$line" SHA256SUMS || {
    echo '文件名、版本或摘要不符' >&2
    exit 1
  }
  echo "验证通过 $file"
)
```

验证通过后，可在文件属性中允许该 AppImage 作为程序执行。系统不支持 FUSE 时，可以用 `--appimage-extract-and-run` 参数运行已验证的文件。

## 验证失败时

请先检查版本、文件名和下载是否完整。如果指纹不符、签名错误或重新下载后摘要仍不匹配，请勿运行该文件，也不要从下载页临时更换公钥来绕过错误。
