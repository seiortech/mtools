# mtools

Native desktop all-in-one utility shell built with Go and MyGo (zero Electron, zero webview).

The core shell is lightweight and closed-source; tools are installed separately as Ed25519-signed plugins via **Plugins → Discover** or local `.zip` bundles.

## Download

Get the latest installers and archives from **[GitHub Releases](https://github.com/seiortech/mtools/releases/latest)**:

| Platform | Architecture | Artifact |
| --- | --- | --- |
| **macOS** | Universal (`arm64` + `amd64`) | `.dmg` (`darwin-universal`) |
| **macOS** | Apple Silicon (`arm64`) | `.dmg` (`darwin-arm64`) |
| **macOS** | Intel (`amd64`) | `.dmg` (`darwin-amd64`) |
| **Windows** | 64-bit (`amd64`) | `mtools.exe` (`windows-amd64`) |
| **Linux** | 64-bit (`amd64`) | `.deb` / `.tar.gz` (`linux-amd64`) |
| **Linux** | ARM64 (`arm64`) | `.deb` / `.tar.gz` (`linux-arm64`) |

Or download via the web directory: **[mtools-web/download](https://mtools-web.seiortech.workers.dev/download)**.

## Verify Checksums

Every release includes a `SHA256SUMS.txt` file. Verify your download before launching:

```sh
# macOS
shasum -a 256 -c SHA256SUMS.txt --ignore-missing

# Linux
sha256sum -c SHA256SUMS.txt --ignore-missing
```

```powershell
# Windows (PowerShell)
Get-FileHash .\mtools.exe -Algorithm SHA256
```

## First-Run Notes

- **macOS (Gatekeeper)**: If macOS warns that the app is from an unidentified developer, right-click `mtools.app` → **Open** (or run `xattr -dr com.apple.quarantine /Applications/mtools.app` after dragging it to Applications).
- **Windows (SmartScreen)**: If Windows Defender SmartScreen appears, click **More info** → **Run anyway**.

## Plugins & Documentation

- **Plugin Directory**: [mtools-web.seiortech.workers.dev](https://mtools-web.seiortech.workers.dev/plugins)
- **Plugin Developer Docs**: [mtools-web.seiortech.workers.dev/docs](https://mtools-web.seiortech.workers.dev/docs)
- **Public Plugin SDK (MIT)**: [github.com/seiortech/mtools-sdk](https://github.com/seiortech/mtools-sdk)

## License

Copyright © 2026 seiortech. All rights reserved. See [`LICENSE`](LICENSE) for binary redistribution terms.
