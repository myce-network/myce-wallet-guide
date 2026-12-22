![MYCE WALLET fees guide](assets/myce-wallet-guide-article-banner.png)

# MYCE Wallet Fees: How Transaction Fees Work

See what the network fee is, where it shows in the wallet and why it changes.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Run the current MYCE WALLET release</a> so the fee shown before a send matches this guide.

Every YCE send carries a small fee paid in YCE to the network, not to MYCE. The wallet shows the fee before you confirm and repeats it on the confirmation screen. Fees set by the network can change when the chain is busy. A send with a low fee can wait longer for a block.

<!-- ARTICLE-BODY-BEGIN -->

## Where the fee appears before you send

Open the send screen, enter the receiving address and the amount. The wallet then shows the fee in YCE beside the total. Read all three values before you press confirm. If the fee looks higher than usual and the payment is not urgent, wait a few minutes and open the send screen again.

The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-send-yce.md">MYCE WALLET send guide</a> covers the address check and the confirmation screen step by step.

## Why the network fee changes

The fee is set by the network, not by the wallet company or by the receiver. When many transactions wait for space in a block, the fee needed for a quick confirmation rises; when the chain is quiet, the fee falls. The MYCE chain adds a block about every 60 seconds, so a typical send confirms after a few blocks.

A cancelled or failed send still spends the fee, because the network already processed the transaction. That is why checking the amount and the fee before you confirm saves coins.

## When a low fee delays confirmation

A transaction with a low fee can stay pending while other transactions fill the next blocks. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-pending-transaction.md">MYCE WALLET pending transaction guide</a> lists the checks to run on a send that has not confirmed yet, including the wallet sync status.

Do not send the same amount a second time while the first transaction is pending. Check the status in the history and wait for the first transaction to confirm or fail.

## Fees and spreads in the wallet exchange

The exchange feature inside MYCE WALLET shows its fee and rate on a separate confirmation screen before you approve a swap. A spread can sit between the buy price and the sell price, and the wallet shows the total so you can compare it with what you expected. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-exchange.md">MYCE WALLET exchange guide</a> explains how to read that screen and what happens after approval.

Start from the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">current MYCE WALLET release</a> and keep the wallet synced so fee estimates stay accurate.

## FAQ

### Who receives the transaction fee?
The network does. The fee pays for including the transaction in a block; MYCE does not take a share of it.

### Can I choose the fee myself?
The wallet shows the fee the network requires before you confirm. If the shown fee is too high for the task, wait for a quieter moment and check again.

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
- [MYCE WALLET send guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-send-yce.md)
- [MYCE WALLET pending transaction guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-pending-transaction.md)
- [MYCE WALLET exchange guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-exchange.md)
- [Run the current MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
