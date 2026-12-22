![MYCE WALLET v3.0.5 release guide](assets/myce-wallet-guide-article-banner.png)

# MYCE Wallet v3.0.5: What the Current Release Includes

The current MYCE WALLET version, its three installers and the chain it connects to.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Open the v3.0.5 MYCE WALLET release</a> to download the current files from the official myce-network GitHub account.

MYCE WALLET v3.0.5 is the current desktop release, published under tag v3.0.5.0 in December 2026. It comes as a Windows EXE, a macOS DMG and a Linux ZIP. The wallet connects to the MYCE (YCE) chain and covers sending, receiving, staking, wallet.dat backup and the built-in exchange feature. The SHA-256 value of each file is published with the release.

<!-- ARTICLE-BODY-BEGIN -->

## The three files in this release

Every platform gets one file with the same version number. The Windows build is myce-wallet-v3.0.5-windows.exe, the macOS build is myce-wallet-v3.0.5-macos.dmg and the Linux build is myce-wallet-v3.0.5-linux.zip. The download block above lists each file with its platform and minimum system requirements.

The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-download.md">MYCE WALLET download guide</a> explains which file to choose and where the official files live.

## What the wallet does on this version

Hold and review YCE, send YCE to an address you checked and receive YCE on a receiving address. Stake YCE from the wallet and back up the wallet with Wallet > File > Backup Wallet. Use the built-in exchange feature to review asset swaps before you approve them. Each screen keeps the amount, the fee and the destination in view before you confirm.

The chain behind the wallet sets the basics: Scrypt, YCE as the ticker, a 60-second block time, a 6-hour staking age, 100,000 YCE masternode collateral and a maximum supply of 250,000,000 YCE.

## Verify v3.0.5 before you install

The install section below holds the SHA-256 check command, and the MYCE WALLET release page holds the published value for each file. Run the check and compare the result with the published value for the same file name. The <a href="https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-checksum.md">MYCE WALLET checksum guide</a> explains what a matching value means and what to do when the two values differ.

A matching value confirms that the file is complete and official. Keep the file in a folder you control until the install finishes.

## Update to v3.0.5 from an older version

Close the wallet, take a backup with Wallet > File > Backup Wallet, then run the v3.0.5 installer over the old version. When the install ends, open the wallet and confirm the version number and your balance. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-update.md">MYCE WALLET update guide</a> gives the full sequence.

The <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">official v3.0.5 MYCE WALLET release</a> is the only place to download the current files. Do not install a copy shared by a message or a video.

## FAQ

### Is v3.0.5 the version to install now?
Yes. v3.0.5, tag v3.0.5.0, is the current release on the myce-network GitHub account. Install it new or use it to update an older wallet.

### Where do I see which version I run?
Open the wallet and check the version in the About window or the app menu. If it shows an older number, install the current release.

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
- [MYCE WALLET update guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-update.md)
- [MYCE WALLET checksum guide](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-checksum.md)
- [MYCE WALLET download guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-download.md)
- [Open the v3.0.5 MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
