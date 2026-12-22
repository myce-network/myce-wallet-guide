![MYCE WALLET restore guide](assets/myce-wallet-guide-article-banner.png)

# MYCE Wallet Restore: Move Your Wallet to a New Computer

Move your wallet.dat backup to a new computer and finish with a working wallet.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Install the current MYCE WALLET release</a> on the new computer before you restore your saved wallet.dat file.

To restore MYCE WALLET, install the current v3.0.5 release on the new computer, open the wallet and load the wallet.dat backup you saved with Wallet > File > Backup Wallet. Wait for the sync to finish, then compare the balance and history with the old computer. Remove the old copy from any computer you stop using, and never send wallet.dat to anyone.

<!-- ARTICLE-BODY-BEGIN -->

## Prepare the new computer

Download and verify the current release from the myce-network GitHub account, then install it and open the app once. Keep the old computer switched off or offline while you work with the backup, so no second wallet touches the same coins during the move. Check that the system clock on the new computer is correct.

If the app has never run on this computer, finish the <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-setup.md">MYCE WALLET setup steps</a> up to the backup screen. Then close that empty wallet so it does not stay open next to the restored one.

## Load the wallet.dat backup

Connect the drive that holds your wallet.dat backup and open the wallet. Choose the option to open or restore an existing wallet and select the saved wallet.dat file. The wallet reads the keys and addresses from the file; the balance appears as the sync reaches the blocks that contain your transactions.

If you do not yet have a backup file, make one on the old computer with Wallet > File > Backup Wallet first. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-backup.md">MYCE WALLET backup guide</a> explains how to save and check the file.

## Let the restored wallet sync

The restored wallet starts syncing with the MYCE network. Keep the computer awake and the wallet open until the progress reaches the end. A balance that looks low or empty during the sync is normal; the wallet needs the full chain to show every transaction.

If the sync stalls, follow the steps in the <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-not-syncing.md">MYCE WALLET sync fix guide</a>. Most stalls end with a restart, a correct clock or a current release.

## Use the wallet on more than one computer

You can run the same wallet on two computers you control, but only one copy holds coins at a time in practice. When you move to a new machine, finish the move and then delete the wallet data from the old machine. Each extra copy is another place where your YCE can be reached.

For the move itself, install the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">official MYCE WALLET release</a> on the new computer. After the move, keep a fresh backup from the new machine with Wallet > File > Backup Wallet and store it offline.

## FAQ

### Where does the restored wallet get its coins?
The coins stay on the MYCE chain. The wallet.dat file holds the keys, and the sync reads the balance from the chain.

### Can I restore with recovery words instead of wallet.dat?
Keep your wallet.dat backup as the restore file. Never type recovery words or a private key into a website, a chat message or a support form.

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
- [MYCE WALLET setup steps](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-setup.md)
- [MYCE WALLET sync fix guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-not-syncing.md)
- [Install the current MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
