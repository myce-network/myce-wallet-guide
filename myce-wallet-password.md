![MYCE WALLET password guide](assets/myce-wallet-guide-article-banner.png)

# MYCE Wallet Password: Reset It and What to Do If You Forget

Change your wallet password with confidence and know the safe path when you forget it.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Use the current MYCE WALLET release</a> when you change or reset a wallet password.

The wallet password unlocks your wallet on the one computer where you set it. If you forget it, restore your saved wallet.dat backup on a computer you control and set a new password there. Keep the backup file and the password in separate safe places, and never share either of them with anyone who offers help.

<!-- ARTICLE-BODY-BEGIN -->

## Change the password while the wallet is open

Open MYCE WALLET, unlock it with your current password and go to the password or security settings in the menu. Enter the old password, then the new one twice. Choose a password you do not use on any other site, with letters, numbers and symbols, and store it on paper away from the computer.

Change the password on a computer you control and keep the room private while you type. Nobody from MYCE asks for your password by email, chat, phone or social media, and no genuine support message asks you to type it into a web page.

## What to do when you forget the password

If you have your wallet.dat backup, restore it on a computer you control and set a new password during the restore. The backup file is the part that holds your keys; the password only locks the wallet on the computer where it was set. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-backup.md">MYCE WALLET backup guide</a> explains how to find and check the wallet.dat file you saved.

If you did not keep a backup file, the wallet cannot open itself for you. Make a backup today with Wallet > File > Backup Wallet so a forgotten password never locks you out of your own coins again.

Without the backup, no person and no service can recover the wallet. That limit protects every holder from anyone who claims to offer wallet recovery.

## Keep the password and the backup apart

Store the password in one private place and the wallet.dat file on an offline drive in another place. Do not store the password inside the same folder as the backup, and do not write it in a note on the same computer. The <a href="https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-security-checklist.md">MYCE WALLET security checklist</a> lists the habits that keep both items safe.

When you move to a new computer, restore the wallet from the backup and choose a fresh password for that machine. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-restore.md">MYCE WALLET restore guide</a> walks through the move from start to finish.

## Keep the wallet on a current release

Install the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">official MYCE WALLET release</a> so password entry and wallet locking match the steps in this guide. After any password change, restart the wallet once and confirm that the new password opens it before you close the session.

## FAQ

### Does the password protect my coins if someone copies my drive?
The password guards the wallet on your computer. Anyone who holds both the wallet.dat file and the password can reach your YCE, so keep the file offline and the password separate.

### Can I use the same password on two computers?
Use a different password for each computer you restore the wallet on. Each computer then has its own lock while the wallet stays the same.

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
- [MYCE WALLET security checklist](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-security-checklist.md)
- [MYCE WALLET restore guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-restore.md)
- [Use the current MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
