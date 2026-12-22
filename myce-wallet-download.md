![MYCE WALLET download guide](assets/myce-wallet-guide-article-banner.png)

# MYCE Wallet Download for Windows, macOS and Linux

Get the official MYCE WALLET installers for all three desktop platforms.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Download the current MYCE WALLET release</a> to get the v3.0.5 installers from the official myce-network GitHub account.

MYCE WALLET v3.0.5 is the current desktop release for the MYCE (YCE) network. It ships as one installer for each platform: a Windows EXE file, a macOS DMG file and a Linux ZIP file. Download only from the official release page in the myce-network GitHub account. Check the SHA-256 value of the file before you run it, then continue with the wallet setup steps.

<!-- ARTICLE-BODY-BEGIN -->

## Pick the installer for your computer

The release page holds three files with the same version number, so choose the one that matches your operating system. The Windows file is myce-wallet-v3.0.5-windows.exe, the macOS file is myce-wallet-v3.0.5-macos.dmg and the Linux file is myce-wallet-v3.0.5-linux.zip. The download block above lists each file with its platform and minimum system requirements.

If you want to know which platform build you need and what each one contains, the <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-requirements.md">MYCE WALLET system requirements</a> page covers Windows, macOS and Linux in one place. It explains the 64-bit Windows requirement, the macOS version floor and the x64 Linux requirement before you spend time on a download.

## Check the file before you install

Every release file has a published SHA-256 value on the MYCE WALLET release page, and the install section below shows the command for your platform. Compare the value your command prints with the published value for the same file name. The <a href="https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-checksum.md">MYCE WALLET SHA-256 checksum guide</a> explains what to do when the two values match and when they do not.

A matching value means the file is complete and comes from the official release. If it does not match, delete the file and download it again from the release page. Do not run an installer that fails the check, even if it came from a link that looked official.

## Install the wallet and open it

Run the installer and follow the on-screen steps. On Windows, SmartScreen can show a warning for a new release; choose More info and then Run anyway. On macOS, open the DMG, drag the app to Applications and right-click the app on the first launch to open it. On Linux, extract the ZIP and start the MYCE WALLET program from the extracted folder.

When the first window opens, the wallet starts its first sync with the MYCE network. The next step is to create your wallet and save a backup. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-setup.md">MYCE WALLET setup guide</a> walks through the first launch, the backup step and a small test transaction.

## Where the official files live

The official files live only in the myce-network GitHub account, in the myce-desktop-wallet repository under Releases. Bookmark that release page instead of saving installer links from messages, videos or search results. When a new version arrives, the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">download page for the latest MYCE WALLET release</a> replaces the old files with the current ones.

## FAQ

### Is the MYCE WALLET free?
Yes. The wallet is free to download on Windows, macOS and Linux. You do not need an account and you do not need a second app for YCE.

### Which file do I need for Linux?
Use myce-wallet-v3.0.5-linux.zip and follow the manual Linux steps in the install section below. Extract the archive and start the wallet program from the extracted folder.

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
- [MYCE WALLET setup guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-setup.md)
- [MYCE WALLET checksum check](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-checksum.md)
- [MYCE WALLET requirements](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-requirements.md)
- [Download the current MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
