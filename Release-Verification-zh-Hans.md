# 验证 OnToGraPh 发布版本

[English](Release-Verification) · [产品更新日志](Product-Changelog)

OnToGraPh 自 0.3.1 起使用新的 OpenPGP 签名密钥。0.2.0 和 0.1.0 各自保留原始签名和公钥。请按下载的版本选择对应的指纹。

## 各版本的公钥和下载链接

- **0.3.1** · 公钥 [ontograph-release-signing-v0.3.1.asc](https://github.com/sev7enITA/OntoGraph/raw/refs/tags/v0.3.1/docs/keys/ontograph-release-signing-v0.3.1.asc) · [GitHub](https://github.com/sev7enITA/OntoGraph/releases/tag/v0.3.1) · [SourceForge](https://sourceforge.net/projects/openontograph/files/python-engine/v0.3.1/)
  OpenPGP 指纹 `5F71FFE4554DBFDD7CFA2409012D01354B146A20`

- **0.2.0** · 公钥 [ontograph-release-signing-v0.2.0.asc](https://github.com/sev7enITA/OntoGraph/raw/refs/tags/v0.3.1/docs/keys/ontograph-release-signing-v0.2.0.asc) · [GitHub](https://github.com/sev7enITA/OntoGraph/releases/tag/v0.2.0) · [SourceForge](https://sourceforge.net/projects/openontograph/files/python-engine/v0.2.0/)
  OpenPGP 指纹 `142CF69763FA1CFD88BEA0690DA25B010521BC53`

- **0.1.0** · 公钥 [ontograph-release-signing.asc](https://github.com/sev7enITA/OntoGraph/raw/refs/tags/v0.3.1/docs/keys/ontograph-release-signing.asc) · [GitHub](https://github.com/sev7enITA/OntoGraph/releases/tag/v0.1.0) · [SourceForge](https://sourceforge.net/projects/openontograph/files/python-engine/v0.1.0/)
  OpenPGP 指纹 `3850837B8584990755E62763F99F4EF6B52CFB72`

## 1. 核对并导入公钥

从上方列表下载对应版本的公钥，并与下载的文件放在同一目录下。在装有 GnuPG 的终端中运行以下命令。验证旧版本时，请按对应条目修改 `version` 和 `key_file`，并使用新的临时密钥环。

```sh
version=0.3.1
key_file=ontograph-release-signing-v0.3.1.asc
verify_home=$(mktemp -d /tmp/ontograph-verify.XXXXXX)
gpg --no-options --homedir "$verify_home" --batch --with-fingerprint \
  --import-options show-only --dry-run --import "$key_file"
```

将 GnuPG 显示的完整主密钥指纹与上方对应的指纹逐一比对。确认文件中只有该公钥后再导入。

```sh
gpg --no-options --homedir "$verify_home" --batch --import "$key_file"
```

## 2. 解压前验证 ZIP 签名

从任一渠道下载 ZIP 和对应的 `.zip.asc` 文件。如果从 GitHub 下载了单独的软件包文件，请在其所在目录中直接执行第 3 步。

```sh
gpg --no-options --homedir "$verify_home" --batch --verify \
  "OnToGraPh-engine-v${version}.zip.asc" "OnToGraPh-engine-v${version}.zip" &&
unzip "OnToGraPh-engine-v${version}.zip" -d "ontograph-kit-$version" &&
cd "ontograph-kit-$version"
```

## 3. 验证清单和两个软件包

在解压后的目录或存放单独下载文件的目录中，验证清单、wheel 和源码包的签名，再根据已签名的 SHA-256 清单核对两个软件包。

```sh
gpg --no-options --homedir "$verify_home" --batch --verify SHA256SUMS.asc SHA256SUMS &&
gpg --no-options --homedir "$verify_home" --batch --verify \
  "ontograph-${version}-py3-none-any.whl.asc" "ontograph-${version}-py3-none-any.whl" &&
gpg --no-options --homedir "$verify_home" --batch --verify \
  "ontograph-${version}.tar.gz.asc" "ontograph-${version}.tar.gz" &&
shasum -a 256 -c SHA256SUMS
```

如果系统提供 sha256sum，可用 `sha256sum -c SHA256SUMS` 代替最后一条命令。

如果签名验证失败或校验和不一致，请停止。所有检查通过后再安装。

## 4. 验证 Git 标签

用同一个临时密钥环验证版本标签的签名。此步骤需要 Git。

```sh
git clone --depth 1 --branch "v$version" https://github.com/sev7enITA/OntoGraph.git "ontograph-tag-$version" &&
GNUPGHOME="$verify_home" git -C "ontograph-tag-$version" \
  -c gpg.format=openpgp -c gpg.program=gpg verify-tag "v$version"
```

[官方仓库验证指南（英文）](https://github.com/sev7enITA/OntoGraph/blob/v0.3.1/docs/RELEASE-VERIFICATION.md)

[openontograph.org](https://openontograph.org/zh/release-verification/)
