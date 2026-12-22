![MYCE WALLET startup fix guide](assets/myce-wallet-guide-article-banner.png)

# MYCE Wallet Not Opening: Fix Startup Problems

Get past a wallet that will not open and back to your balance and history.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Download the current MYCE WALLET release</a> first; a clean install of v3.0.5 fixes most startup problems.

If MYCE WALLET does not open, check that the install finished, restart the computer and confirm that the drive has free space. A wrong system date or an old version can stop the app at startup. If the problem stays, reinstall the current v3.0.5 release over the old one; your wallet.dat file stays where you saved it.

<!-- ARTICLE-BODY-BEGIN -->

## Check the install and the platform requirements

Open the program folder and confirm that the wallet program is present. If the file is missing, the installer did not finish; run it again from the official release page. Compare your operating system with the <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-requirements.md">MYCE WALLET platform requirements</a> to make sure the computer can run the current build.

On Windows, a new release can trigger a SmartScreen warning; choose More info and then Run anyway. On macOS, open the app with a right-click and choose Open on the first launch. On Linux, extract the ZIP and start the program from the extracted folder.

## Restart the computer and check the clock

Close every window of the wallet, restart the computer and open the app again. Then check the system date and time; the wallet expects an accurate clock, and a wrong date can stop it from starting or syncing. Turn on automatic time sync in your operating system.

Check the free space on the drive that holds the wallet data. The wallet stores the full chain on disk, so a full drive leaves no room to open the database.

## Reinstall the current release

Download the installer again from the official release page and run it over the old version. Close the wallet before you start. Your coins are not in the program files; they are in the chain and in your wallet.dat backup, so a reinstall does not move or delete them.

The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-update.md">MYCE WALLET update guide</a> shows how to keep your data during the install and how to confirm the new version number afterwards.

## Confirm the installer is genuine

Before you run the new installer, compare its SHA-256 value with the published value for the same file name. The <a href="https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-checksum.md">MYCE WALLET checksum guide</a> explains the check for Windows, macOS and Linux. A matching value means the file is complete and official; a mismatch means download it again.

If the wallet still does not open after a clean reinstall of the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">current MYCE WALLET release</a>, free more disk space and try once more. Then start the wallet while the computer is connected to the internet so the first connection can complete.

## FAQ

### Will a reinstall delete my YCE?
No. A reinstall replaces program files only. Your coins stay on the MYCE chain, and your wallet.dat backup stays in the folder where you saved it.

### Why does the app close straight after it opens?
Usually because the system clock is wrong, the drive is full, or the install did not finish. Fix those three checks, then run the installer again.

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
- [MYCE WALLET platform requirements](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-requirements.md)
- [MYCE WALLET update guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-update.md)
- [MYCE WALLET checksum guide](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-checksum.md)
- [Download the current MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
