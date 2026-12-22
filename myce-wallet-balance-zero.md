![MYCE WALLET balance zero guide](assets/myce-wallet-guide-article-banner.png)

# MYCE Wallet Balance Zero? Check Sync and Receiving Address

Find out why the balance reads zero and how to see the right amount.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Download the current MYCE WALLET release</a> before you run the checks below on your wallet.

A zero balance usually has a simple cause: the first sync is unfinished, the coins went to another address or wallet, or the wrong wallet.dat file was opened. Check the sync indicator first, then the receiving address, then the backup you restored. Do not create a new wallet before you finish these checks.

<!-- ARTICLE-BODY-BEGIN -->

## Wait for the sync to finish

The wallet reads your balance from the MYCE chain, and the number is complete only after the sync ends. Look at the progress indicator and keep the computer awake with the wallet open. On the first run the sync can take a long time, and an empty balance during that time is normal.

If the progress stops for many minutes, follow the <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-not-syncing.md">MYCE WALLET sync troubleshooting steps</a>, starting with the current release and the system clock.

## Check the receiving address

Open the receive screen and compare the address with the one the sender used. A payment sent to a different address does not appear in this wallet, even when the wallet is fully synced. Ask the sender for the transaction ID and check the destination address with them.

The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-receive-yce.md">MYCE WALLET receive guide</a> shows how to read your address and how to check it with the payer before a send.

## Check the right backup was restored

If you restored a wallet from wallet.dat, confirm that you opened the newest backup file and not an older copy from before your coins arrived. On a computer with more than one wallet, switch between wallets in the app and look at each balance. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-restore.md">MYCE WALLET restore guide</a> explains how to load the correct file.

If you restored the right file on a new computer, wait for the sync to finish before you conclude that the balance is wrong. A fresh wallet on a computer that already has chain data syncs much faster.

## Confirm the wallet is the official release

A fake or modified wallet can show a different address and a balance of zero. Compare your installer with the published SHA-256 value on the MYCE WALLET release page, and start again from the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">official MYCE WALLET release</a> if the value does not match.

Once the checks end, make a fresh backup with Wallet > File > Backup Wallet and keep it offline.

## FAQ

### My wallet is new and shows zero. Is that an error?
No. A new wallet holds no YCE until someone sends some to its receiving address.

### I sent YCE to my wallet and the balance is still zero. What next?
Let the sync finish first. Then compare the receiving address with the send details and ask the sender for the transaction ID.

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
- [MYCE WALLET sync troubleshooting steps](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-not-syncing.md)
- [MYCE WALLET receive guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-receive-yce.md)
- [MYCE WALLET restore guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-restore.md)
- [Download the current MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
