![MYCE WALLET backup guide](assets/myce-wallet-guide-article-banner.png)

# MYCE Wallet Backup: Save Your wallet.dat File Safely

Create a wallet.dat backup with File > Backup Wallet and store it offline.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Download the current MYCE WALLET release</a> so the backup comes from the current v3.0.5 wallet.

Open the wallet and choose Wallet > File > Backup Wallet. Save the generated wallet.dat file on a drive you control, away from the computer, and keep a second copy in another safe place. Make a new backup after every update and before you move to a new computer. Nobody from MYCE needs your wallet.dat file, your password or any recovery words.

<!-- ARTICLE-BODY-BEGIN -->

## Create the backup with File > Backup Wallet

Open MYCE WALLET on the computer that holds your YCE. In the menu bar choose Wallet, then File, then Backup Wallet. Pick a folder on an external drive or another location you control and save the wallet.dat file with a name you recognise. The wallet writes the file at that moment, so every address and key in the wallet is included.

Keep the backup on storage you own. Do not send the file through email, chat, cloud sharing links or a support form. Anyone who holds wallet.dat and your password can reach your YCE, which is why the file stays offline and private.

## Store the file where only you can reach it

Use two separate copies in two separate places, for example one external drive at home and one offline drive in another safe location. Label the drives with a date, not with your password. Keep the password in your head or on paper in a different place from the backup file.

The <a href="https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-seed-phrase.md">MYCE WALLET seed phrase safety guide</a> explains why recovery words and the wallet file follow the same rule: they stay with you and never go to a website, a message thread or a caller.

## Take a fresh backup at the right moments

Make a new backup after you update to a new version, after you add many new receiving addresses, and before you move the wallet to another computer. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-update.md">MYCE WALLET update guide</a> puts the backup step first because an update replaces program files on the computer and you want a current copy of wallet.dat before it starts.

Date each copy and keep the last two working backups. If the newest file turns out to be damaged, the older copy still opens your wallet.

Before you set up a backup routine on a new computer, install the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">current MYCE WALLET release</a> from the official release page and make the first backup from that wallet.

## Check that the backup opens your wallet

Restore the backup on a second computer you control, or in a clean folder on a test machine. Install the same current release, open the wallet and load the saved wallet.dat, then wait for the sync to finish. Compare the balance and history with the main wallet. When they match, remove the test copy from that computer.

The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-restore.md">MYCE WALLET restore guide</a> walks through the move step by step. Delete the test copy afterwards so only the places you choose hold your wallet.

## FAQ

### What should I back up first?
The wallet.dat file, made with Wallet > File > Backup Wallet. Save that file before you receive any YCE and before you change any wallet setting.

### Can I back up the wallet later?
Yes, Wallet > File > Backup Wallet works at any time. A backup taken before your first coin is still the safest starting point.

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
- [MYCE WALLET restore guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-restore.md)
- [MYCE WALLET seed phrase safety](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-seed-phrase.md)
- [MYCE WALLET update guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-update.md)
- [Download the current MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
