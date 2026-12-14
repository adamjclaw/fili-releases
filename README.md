# Fili Desktop Helper Releases

Off-host Ed25519-signed releases of `fili-helper` and the pinned release verification key (`fili-release.pub`, SHA-256: `6ae1b33441b03a4eec55047929f2b16e71ff1deca5278bc925352a695db88f19`).

## Verify and Install (macOS Apple Silicon — v1.1.0)

1. Download `fili-helper-v1.1.0-macos-arm64.tar.gz` and `SHA256SUMS` from the [latest release](https://github.com/adamjclaw/fili-releases/releases/latest).
2. Verify the archive checksum and unpack:

```sh
shasum -a 256 -c SHA256SUMS --ignore-missing
tar -xzf fili-helper-v1.1.0-macos-arm64.tar.gz
```

3. Verify the Ed25519 bundle signature and install `~/.local/bin/fili-helper` and `~/fili-personal/`:

```sh
./release-bundle/fili-helper install ./release-bundle --public-key ./fili-release.pub
export PATH="$HOME/.local/bin:$PATH"
```

4. Copy the one-time pairing command from your Fili portal and approve your computer in the browser.
