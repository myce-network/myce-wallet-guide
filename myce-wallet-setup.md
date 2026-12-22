![MYCE WALLET setup guide](assets/myce-wallet-guide-article-banner.png)

# MYCE Wallet Setup: Install, Create the Wallet and Back Up

Set up the desktop wallet in four steps and save your first backup.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Get the official MYCE WALLET release</a> before you begin, so setup starts with the current v3.0.5 files.

Setup takes four steps: install the current v3.0.5 release, create a new wallet, save the wallet.dat backup with Wallet > File > Backup Wallet, and let the wallet finish its first sync. Write your password down in a safe place before you continue. A small test transaction then confirms that sending and receiving work on your computer.

<!-- ARTICLE-BODY-BEGIN -->

## What you need before the first launch

Have a pen and paper ready, use a computer you control, and check that the date and time on the computer are correct. The wallet needs disk space for the chain data it syncs, so keep a few gigabytes free. You do not need an account with anyone, and you never send YCE to activate the wallet.

Choose your operating system on the official release page. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-download.md">MYCE WALLET download page</a> lists the Windows EXE, the macOS DMG and the Linux ZIP, with the supported version of each system.

## Install the wallet and create your first wallet

Run the installer and finish the on-screen steps. When the app opens for the first time, choose the option to create a new wallet. Pick a password you do not use anywhere else, and store it separately from your wallet backup. The password unlocks the wallet on this computer only, so keep it where you can find it but where nobody else can read it.

The first window then starts syncing with the MYCE network. Leave the wallet open while the sync runs. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-not-syncing.md">MYCE WALLET sync troubleshooting guide</a> explains what to expect on the first run and what to check if progress stops.

## Save your wallet.dat backup

Open Wallet > File > Backup Wallet and save the generated wallet.dat file to a safe location, such as an external drive you control. This file is the backup you need if the computer fails or you move to a new machine. Do not email the file to yourself, upload it to a cloud folder you share, or send it to anyone who offers help.

Make the backup before you receive any real YCE. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-backup.md">MYCE WALLET backup guide</a> explains where to keep the file, how to check it, and when to take a fresh copy after an update.

## Wait for the first sync to finish

The balance is not complete until the sync finishes. Keep the computer on and the wallet open, and check the progress indicator from time to time. On a slow connection the first sync takes longer, so plan for it. Until it ends, the wallet can show an empty balance even when coins are on the way.

Once the sync finishes, check the receiving screen and copy your address. Send a small test amount to the wallet, or ask a trusted person to send a small amount, and confirm that it appears in the history. Keep the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">current MYCE WALLET release</a> in place; there is nothing else to install.

## FAQ

### Do I need a recovery phrase to set up the wallet?
No. Your backup is the wallet.dat file created with Wallet > File > Backup Wallet. Never type recovery words or a private key into a website, a chat or a support form.

### What if the first sync is still running after an hour?
Let it continue and keep the computer awake. The first sync depends on your connection and computer, and turning the machine off can interrupt the process.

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
- [MYCE WALLET download page](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-download.md)
- [MYCE WALLET backup guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-backup.md)
- [MYCE WALLET sync troubleshooting](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-not-syncing.md)
- [Get the official MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
