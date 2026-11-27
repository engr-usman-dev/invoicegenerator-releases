# Ledgerly releases

Download-only repository for **Ledgerly**, a private, single-owner invoicing and
business workspace. The source code lives in a private repository; only the
built desktop apps are published here.

## Download

| Platform | File |
| --- | --- |
| Windows (64-bit) | [Ledgerly-windows-x64.exe](https://github.com/engr-usman-dev/invoicegenerator-releases/releases/latest/download/Ledgerly-windows-x64.exe) |
| Linux (x86_64) | [Ledgerly-linux-x86_64.AppImage](https://github.com/engr-usman-dev/invoicegenerator-releases/releases/latest/download/Ledgerly-linux-x86_64.AppImage) |
| Checksums | [SHA256SUMS.txt](https://github.com/engr-usman-dev/invoicegenerator-releases/releases/latest/download/SHA256SUMS.txt) |

No installation is required: the Windows build is a single portable `.exe` and
the Linux build is an AppImage.

## Verify the download

```powershell
Get-FileHash .\Ledgerly-windows-x64.exe -Algorithm SHA256
```

```bash
chmod +x Ledgerly-linux-x86_64.AppImage
sha256sum -c SHA256SUMS.txt
```

## First run

- **Windows:** double-click the `.exe`. If SmartScreen says "Windows protected
  your PC", choose **More info -> Run anyway** (the build is not code-signed).
- **Linux:** run `chmod +x Ledgerly-linux-x86_64.AppImage` once, then launch it.

The app starts a local server on `127.0.0.1` only and opens its own window.
Your data stays on your machine in the user profile folder; back it up from the
in-app settings with the encrypted export.

## Support

This repository only hosts release binaries. Bug reports and questions: open an
issue here and it will be triaged.