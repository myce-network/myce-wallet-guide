![MYCE WALLET receive YCE guide](assets/myce-wallet-guide-article-banner.png)

# How to Receive YCE in the MYCE Wallet

Share your receiving address and watch the payment arrive in your history.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Download the current MYCE WALLET release</a> and finish the first sync before you share your address with anyone.

Open the receive screen, copy your receiving address and send it to the payer. Read the first and last characters to them over a channel you trust. Your address can only receive YCE, so it is safe to share. A payment shows in the history after it is sent and again when the network confirms it.

<!-- ARTICLE-BODY-BEGIN -->

## Copy your receiving address

Open MYCE WALLET and go to the receive screen. The wallet shows an address made of letters and numbers; copy it with the button beside the address. Compare the first and last few characters on your screen with the pasted text before you send the message.

Each wallet can show more than one receiving address, and all of them belong to the same wallet. Any of your addresses brings YCE into the same balance, so you can use the current one for each new payment.

## Share the address and check the first characters

Send the address to the payer in the channel you normally use, then confirm the first and last characters with them in a second message or a call. A payer who copies the wrong characters sends the coin to a different address, and that send cannot be undone. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-send-yce.md">MYCE WALLET send guide</a> explains the same check from the sender side.

Your address is not a password and not a backup. It is safe to share with someone who is about to pay you. Your wallet.dat file, your password and any recovery words stay private.

## Watch the payment arrive in your history

After the payer sends YCE, the transaction appears in your history with a status and an amount. A transaction is usually confirmed within a short time, and the balance updates as the network accepts it. If the wallet shows zero after the payer says they sent the coin, check that the sync has finished.

The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-balance-zero.md">MYCE WALLET balance zero guide</a> lists the checks for an empty balance, including the correct wallet and a completed sync.

## Keep the receiving wallet trustworthy

Make sure the wallet you share is the official current release, checked against the published SHA-256 value. The <a href="https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-checksum.md">MYCE WALLET checksum guide</a> explains the check in two minutes. A fake copy of the app can show a different address from the one your real wallet holds.

If you receive YCE on a new computer, wait for that wallet to finish its first sync before you treat the balance as final. The install section below puts the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">official MYCE WALLET release</a> on your machine.

## FAQ

### Do I need a new address for every payment?
No. You can share the same receiving address again. A fresh address from the receive screen also works and keeps your history easier to read.

### Can I share my receiving address in a public group?
It is safe from theft because the address can only receive. Still, share it in a direct message so the payer and you can check the characters together.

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
- [MYCE WALLET balance zero guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-balance-zero.md)
- [MYCE WALLET checksum guide](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-checksum.md)
- [Download the current MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
