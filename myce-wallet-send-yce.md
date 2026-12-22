![MYCE WALLET send YCE guide](assets/myce-wallet-guide-article-banner.png)

# How to Send YCE in the MYCE Wallet

Send YCE to an address you checked, with the fee in view before you confirm.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Run the current MYCE WALLET release</a> before you send YCE, so the send screen matches the steps below.

To send YCE, open the send screen, paste the receiving address, enter the amount and read the fee shown before you confirm. Check the address, the amount and the fee on the confirmation screen. A confirmed transaction cannot be cancelled or reversed, so a small test send first is a good habit.

<!-- ARTICLE-BODY-BEGIN -->

## Enter and check the receiving address

Ask the receiver for their address and compare the first and last few characters with what they told you. Paste the address into the send field and read it again after pasting. If you copy an address from a chat or a message, confirm it with the receiver in a second channel before you send anything.

The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-receive-yce.md">MYCE WALLET receive guide</a> shows what your own receiving address looks like and how to check it before you share it. The same check protects both sides of a transfer.

## Review the amount and the fee before you confirm

Enter the amount in YCE and look at the fee the wallet shows. The fee is paid in YCE and goes to the network, not to MYCE. The confirmation screen repeats the address, the amount and the fee; if anything differs from what you intended, cancel and start the send again.

The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-fees.md">MYCE WALLET fees guide</a> explains how the network sets the fee and why it can change when the network is busy.

## Follow the transaction to confirmation

After you confirm, the transaction appears in the history with a status. A pending status means the network has not added it to a block yet. Do not send the same amount a second time while the first one is pending. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-pending-transaction.md">MYCE WALLET pending transaction guide</a> explains how to check whether the first send is moving.

Most transactions settle within a short time. A new block is added about every 60 seconds on the MYCE chain, so a send usually confirms after a few blocks.

## Know what a send cannot do

Once a transaction is confirmed, the network records it permanently. Neither you nor MYCE can reverse it, and the wallet has no undo button. That is why the confirmation screen asks you to read the three details before you approve.

Keep a note of the date, the amount and the transaction ID from the history. If you ever need help, those details let someone trace the transfer. Start from the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">current MYCE WALLET release</a> so the wallet shows the full send flow.

## FAQ

### Can a transaction be reversed?
No. A confirmed transaction is permanent on the MYCE chain, so check the address, amount and fee before you approve any send.

### Why does the wallet ask for a fee?
The fee pays the network that confirms your transaction. MYCE does not receive it, and the wallet shows the amount before you confirm.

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
- [MYCE WALLET receive guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-receive-yce.md)
- [MYCE WALLET fees guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-fees.md)
- [MYCE WALLET pending transaction guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-pending-transaction.md)
- [Run the current MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
