![MYCE WALLET pending transaction guide](assets/myce-wallet-guide-article-banner.png)

# MYCE Wallet Pending Transaction: What to Check

A pending send is not lost. Check these items and let the network confirm it.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Install the current MYCE WALLET release</a> first; a synced, current wallet shows the true status of a pending send.

A pending transaction means the network has not added your send to a block yet. Check that the wallet is fully synced, that the fee was normal and that the address is correct on the confirmation screen. Do not send the same amount again while the first transaction is pending. Most sends confirm within a short time.

<!-- ARTICLE-BODY-BEGIN -->

## Check the sync status first

Open MYCE WALLET and look at the sync indicator. A wallet that has not finished syncing can show an old status or a missing confirmation even when the network has accepted the transaction. Keep the wallet open until the sync finishes, then read the history again.

If the sync is stuck, the <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-not-syncing.md">MYCE WALLET sync guide</a> lists the fixes in order: current release, correct clock, free disk space and a restart.

## Review the fee and the transaction details

Open the transaction in the history and check the fee, the amount and the address. A low fee can leave a transaction waiting while higher-fee sends fill the next blocks. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-fees.md">MYCE WALLET fees guide</a> explains why the fee changes with network traffic and how the wallet shows it before you send.

Write down the transaction ID from the history. It is the reference you need to look up the send in the <a href="https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-block-explorer.md">MYCE block explorer</a> and to quote when you ask for help.

## Avoid sending twice

Sending the same amount again while the first send is pending can leave you with two payments. Wait for the first transaction to confirm or fail. If the network rejects it, the amount returns to your balance and the fee is spent.

Check the history again after a few minutes. The MYCE chain adds a block about every 60 seconds, so a normal send confirms quickly once a block includes it.

## Know when the send is final

Once a block confirms the transaction, the send is final and cannot be reversed. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-send-yce.md">MYCE WALLET send guide</a> explains the confirmation screen and why it asks you to verify three details before you approve.

Keep the wallet on the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">current MYCE WALLET release</a> so the status display and the transaction history match the network.

## FAQ

### How long does a pending transaction take?
Usually a few minutes. The chain aims for a block every 60 seconds, and a transaction confirms once a block includes it.

### Is my money gone while the transaction is pending?
No. The amount is still part of your balance until a block confirms the send. A rejected transaction leaves the amount with you and spends only the fee.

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
- [MYCE WALLET sync guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-not-syncing.md)
- [MYCE WALLET fees guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-fees.md)
- [MYCE WALLET send guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-send-yce.md)
- [Install the current MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
