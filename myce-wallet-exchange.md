![MYCE WALLET exchange guide](assets/myce-wallet-guide-article-banner.png)

# MYCE Wallet Exchange: How Asset Swaps Work

Review the amount, the fee and the rate before you approve a swap inside the wallet.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Run the current MYCE WALLET release</a> to use the exchange feature that comes with v3.0.5.

The exchange feature lets you change one digital asset into another without leaving MYCE WALLET. The wallet shows the amount you give up, the amount you receive, the fee and the rate on one confirmation screen. Nothing happens until you approve that screen. An exchange cannot be reversed once it completes, so read every detail first.

<!-- ARTICLE-BODY-BEGIN -->

## Read the exchange confirmation screen

Choose the asset you hold and the asset you want to receive, then enter the amount. The wallet shows the amount you give up, the amount you would receive, the fee and the rate on a single screen. Check that the pair and the amounts are what you intended before you confirm. If something looks different, cancel and start again.

Fees and rates are shown separately. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-fees.md">MYCE WALLET fees guide</a> explains how fees are displayed and why they change with network traffic.

## Understand rates and spreads

Some exchanges include a spread, which is the difference between the buying price and the selling price. Where a spread applies, the wallet shows it so you can compare the total cost with what you expected. Prices can move quickly, so the rate on the screen at the moment you approve is the only rate that matters.

Do not rely on a rate you saw earlier, on another website or in a message from someone you do not know. Past rates are not a guide to future rates, and the wallet does not promise a particular price.

## Prepare before you exchange

Make sure your wallet.dat backup is saved and your password is stored in a safe place. The <a href="https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-security-checklist.md">MYCE WALLET security checklist</a> lists the checks that take a minute and prevent most losses. Start with a small amount the first time you use the exchange feature so you can see how the process looks with a low stake.

Keep the computer updated and the wallet on the current release. A wallet you do not leave open and unattended is less exposed. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-password.md">MYCE WALLET password guide</a> covers locking the wallet while you think over a rate.

## Know what happens after you approve

An exchange completes at the rate shown when you approved it. It can fail or be delayed by network conditions, and the amount you receive can differ from the preview if the market moves before it completes. The wallet has no undo button, so check the details again if the screen stays open for a while.

The exchange feature is part of the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">current MYCE WALLET release</a> alongside sending, receiving and staking. You do not need to use it to hold YCE.

## FAQ

### Can I cancel an exchange after I approve it?
No. Once you approve the confirmation screen, the exchange proceeds and cannot be reversed. Check the pair, amounts, fee and rate before you press confirm.

### Where do the rates come from?
The wallet shows the rate available at the moment of the exchange. Treat any price you saw elsewhere as out of date and check the confirmation screen instead.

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
- [MYCE WALLET fees guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-fees.md)
- [MYCE WALLET security checklist](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-security-checklist.md)
- [MYCE WALLET password guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-password.md)
- [Run the current MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
