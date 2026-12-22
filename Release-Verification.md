# Verify an OnToGraPh release

[简体中文](Release-Verification-zh-Hans) · [Product changelog](Product-Changelog)

OnToGraPh rotated its OpenPGP signing key starting with version 0.3.1. Versions 0.2.0 and 0.1.0 each keep their original signatures and public key. Use the fingerprint for the version you downloaded.

## Public keys and downloads by version

- **0.3.1** · Public key [ontograph-release-signing-v0.3.1.asc](https://github.com/sev7enITA/OntoGraph/raw/refs/tags/v0.3.1/docs/keys/ontograph-release-signing-v0.3.1.asc) · [GitHub](https://github.com/sev7enITA/OntoGraph/releases/tag/v0.3.1) · [SourceForge](https://sourceforge.net/projects/openontograph/files/python-engine/v0.3.1/)
  OpenPGP fingerprint `5F71FFE4554DBFDD7CFA2409012D01354B146A20`

- **0.2.0** · Public key [ontograph-release-signing-v0.2.0.asc](https://github.com/sev7enITA/OntoGraph/raw/refs/tags/v0.3.1/docs/keys/ontograph-release-signing-v0.2.0.asc) · [GitHub](https://github.com/sev7enITA/OntoGraph/releases/tag/v0.2.0) · [SourceForge](https://sourceforge.net/projects/openontograph/files/python-engine/v0.2.0/)
  OpenPGP fingerprint `142CF69763FA1CFD88BEA0690DA25B010521BC53`

- **0.1.0** · Public key [ontograph-release-signing.asc](https://github.com/sev7enITA/OntoGraph/raw/refs/tags/v0.3.1/docs/keys/ontograph-release-signing.asc) · [GitHub](https://github.com/sev7enITA/OntoGraph/releases/tag/v0.1.0) · [SourceForge](https://sourceforge.net/projects/openontograph/files/python-engine/v0.1.0/)
  OpenPGP fingerprint `3850837B8584990755E62763F99F4EF6B52CFB72`

## 1. Check and import the public key

Download the public key from the version list and save it alongside the downloaded files. Run these commands in a shell with GnuPG. For an older release, change both `version` and `key_file` to match its row and use a fresh temporary keyring.

```sh
version=0.3.1
key_file=ontograph-release-signing-v0.3.1.asc
verify_home=$(mktemp -d /tmp/ontograph-verify.XXXXXX)
gpg --no-options --homedir "$verify_home" --batch --with-fingerprint \
  --import-options show-only --dry-run --import "$key_file"
```

Compare the complete primary fingerprint shown by GnuPG with the corresponding fingerprint above. Confirm the file contains only that public key before importing it.

```sh
gpg --no-options --homedir "$verify_home" --batch --import "$key_file"
```

## 2. Verify the ZIP before extracting it

Download the ZIP and its matching `.zip.asc` file from either channel. If you downloaded the standalone package files from GitHub, go to step 3 in their directory.

```sh
gpg --no-options --homedir "$verify_home" --batch --verify \
  "OnToGraPh-engine-v${version}.zip.asc" "OnToGraPh-engine-v${version}.zip" &&
unzip "OnToGraPh-engine-v${version}.zip" -d "ontograph-kit-$version" &&
cd "ontograph-kit-$version"
```

## 3. Verify the manifest and both packages

In the extracted ZIP or the directory containing the standalone assets, verify the signatures for the manifest, the wheel and the source archive. Then check both files against the signed SHA-256 manifest.

```sh
gpg --no-options --homedir "$verify_home" --batch --verify SHA256SUMS.asc SHA256SUMS &&
gpg --no-options --homedir "$verify_home" --batch --verify \
  "ontograph-${version}-py3-none-any.whl.asc" "ontograph-${version}-py3-none-any.whl" &&
gpg --no-options --homedir "$verify_home" --batch --verify \
  "ontograph-${version}.tar.gz.asc" "ontograph-${version}.tar.gz" &&
shasum -a 256 -c SHA256SUMS
```

On systems with sha256sum, you can use `sha256sum -c SHA256SUMS` in place of the last command.

Stop if a signature check fails or a checksum differs. Wait for all checks to pass before installing a package.

## 4. Verify the Git tag

Use the same temporary keyring to check the signed version tag. This requires Git.

```sh
git clone --depth 1 --branch "v$version" https://github.com/sev7enITA/OntoGraph.git "ontograph-tag-$version" &&
GNUPGHOME="$verify_home" git -C "ontograph-tag-$version" \
  -c gpg.format=openpgp -c gpg.program=gpg verify-tag "v$version"
```

[Canonical repository guide](https://github.com/sev7enITA/OntoGraph/blob/v0.3.1/docs/RELEASE-VERIFICATION.md)

[openontograph.org](https://openontograph.org/release-verification/)
