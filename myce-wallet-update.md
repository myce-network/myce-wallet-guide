![MYCE WALLET update guide](assets/myce-wallet-guide-article-banner.png)

# How to Update the MYCE Wallet to v3.0.5

Back up wallet.dat, install v3.0.5 over the old version and confirm the change.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Download the current MYCE WALLET release</a> to update to v3.0.5 from the official myce-network GitHub account.

To update MYCE WALLET, close the app, make a fresh backup with Wallet > File > Backup Wallet, download the v3.0.5 installer for your platform and run it over the old version. Check the SHA-256 value of the file first. When the install ends, open the wallet and confirm the version number and your balance.

<!-- ARTICLE-BODY-BEGIN -->

## Back up before you update

Open the wallet and choose Wallet > File > Backup Wallet. Save the generated wallet.dat file to a drive you control and keep it separate from the installer. The backup protects you if the update is interrupted or if you decide to move to a new computer afterwards.

The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-backup.md">MYCE WALLET backup guide</a> explains how to store the file and how to check that it opens the wallet.

## Check what the new release changes

Version v3.0.5 is the current release on the myce-network GitHub account, with one installer for Windows, one for macOS and one for Linux. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-v3-0-5.md">MYCE WALLET v3.0.5 release page</a> lists the three files, the current version number and the chain details that stay the same across updates.

Read that page before you install so you know which file matches your computer. The Windows build is a 64-bit EXE, the macOS build is a DMG and the Linux build is a ZIP with manual steps.

## Verify and run the installer

Use the install section below for your platform: it gives the download, the SHA-256 check command and the launch steps. Compare the value your command prints with the published value on the MYCE WALLET release page. The <a href="https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-checksum.md">MYCE WALLET checksum guide</a> explains what a mismatch means and when to download the file again.

Close the old wallet, run the new installer and finish the on-screen steps. On Windows, SmartScreen can warn on a new release; choose More info and then Run anyway. On macOS, open the DMG and replace the app in Applications. On Linux, extract the ZIP and start the program from the new folder.

## Confirm the update finished

Open the wallet and check the version number in the About window or the app menu. Then wait for the sync to settle and compare the balance and history with the figures before the update. If the wallet does not open after the update, reinstall the same release and check the system clock and free disk space.

After a successful update, take a new backup with Wallet > File > Backup Wallet and keep the previous copy until the new one is checked. The <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">official MYCE WALLET release page</a> always holds the current version for the next update.

## FAQ

### Do I need to remove the old version first?
On Windows and macOS, running the new installer over the old version is enough. On Linux, extract the new ZIP and start the wallet from the new folder, then remove the old folder.

### Will my balance change during the update?
No. Your coins stay on the MYCE chain. The wallet shows the same balance after the sync catches up with the current block.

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
- [MYCE WALLET backup guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-backup.md)
- [MYCE WALLET v3.0.5 release details](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-v3-0-5.md)
- [MYCE WALLET checksum guide](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-checksum.md)
- [Download the current MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
