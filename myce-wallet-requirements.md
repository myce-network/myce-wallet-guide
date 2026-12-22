![MYCE WALLET requirements guide](assets/myce-wallet-guide-article-banner.png)

# MYCE Wallet Requirements for Windows, macOS and Linux

Check the system each installer needs before you download the wallet files.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Download the current MYCE WALLET release</a> for the platform your computer meets.

MYCE WALLET runs on Windows 10 (1909) or later in 64-bit, on macOS 12 or later, and on x64 Linux with Ubuntu 20.04 or later or an equivalent system. The release offers one file for each of these platforms. Check the list above and your operating system version first, then choose the matching installer.

<!-- ARTICLE-BODY-BEGIN -->

## Windows requirements

The Windows build is a 64-bit EXE installer. It needs Windows 10 version 1909 or later on a 64-bit computer. Most current Windows machines meet this; if Windows Update offers a newer feature update, install it before the wallet.

Download the Windows file from the release and check its SHA-256 value before you run it. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-download.md">MYCE WALLET download guide</a> covers the install flow for Windows, macOS and Linux.

## macOS requirements

The macOS build is a DMG file and needs macOS 12 or later. Open the DMG, drag the app to Applications and right-click the app on the first launch to open it. Check the system version in About This Mac if you are not sure which release your computer runs.

If your Mac is older than macOS 12, update the operating system first. The current wallet needs the newer system libraries.

## Linux requirements

The Linux build is an x64 ZIP file for Ubuntu 20.04 or later or an equivalent system. The Linux install is manual: download the ZIP, verify its SHA-256 value, extract the archive and start the MYCE WALLET program from the extracted folder. Keep the extracted folder in a place you control, such as your home directory.

The <a href="https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-checksum.md">MYCE WALLET checksum guide</a> explains the verification step for all three platforms in plain words. Run it before you open the program.

## Disk space and first launch

The wallet stores the full MYCE chain on disk, so keep several gigabytes free on the drive that holds the wallet data. After the install, the first launch starts the first sync; the <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-setup.md">MYCE WALLET setup guide</a> gives the steps from the first window to the first backup.

Install the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">current MYCE WALLET release</a> that matches your system. The same wallet works on all three platforms, so you can move your wallet.dat backup between them.

## FAQ

### Does the wallet run on 32-bit Windows?
No. The Windows installer is a 64-bit build for Windows 10 (1909) or later. Use a 64-bit system.

### What does the wallet need on Linux?
An x64 system such as Ubuntu 20.04 or later or an equivalent distribution. Use the ZIP file and the manual extraction steps.

<!-- ARTICLE-BODY-END -->

## How to install MYCE WALLET

### Windows
Quick install (CMD, PowerShell or Git Bash):

```cmd
curl.exe -fLo setup.exe https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe
powershell.exe -NoProfile -Command "Start-Process ./setup.exe"
```

Manual install:
1. Download <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe">myce-wallet-v3.0.5-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with the SHA-256 value on the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">MYCE WALLET release page</a>.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg">myce-wallet-v3.0.5-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with the SHA-256 value on the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">MYCE WALLET release page</a>.

```bash
shasum -a 256 setup.dmg
```

### Linux
Manual install (no quick install command for this file):
1. Download <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip">myce-wallet-v3.0.5-linux.zip</a>.
2. Extract the ZIP archive to a folder you control.
3. Open the extracted folder and start the MYCE WALLET program.

Check the download: run the command below and compare the result with the SHA-256 value on the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">MYCE WALLET release page</a>.

```bash
sha256sum myce-wallet-v3.0.5-linux.zip
```


## Related guides
- [MYCE WALLET download guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-download.md)
- [MYCE WALLET checksum guide](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-checksum.md)
- [MYCE WALLET setup guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-setup.md)
- [Download the current MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
