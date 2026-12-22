![MYCE WALLET sync fix guide](assets/myce-wallet-guide-article-banner.png)

# MYCE Wallet Not Syncing: Fix a Stuck Sync

Get the wallet past a stuck sync and back in step with the MYCE network.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Install the current MYCE WALLET release</a> first; every fix in this guide starts from the v3.0.5 wallet.

A wallet that stops syncing usually needs the current release, a correct system clock and enough free disk space. Restart the wallet and keep the computer awake while it reconnects. On the first sync, the process can take a long time on a slow connection. If the progress bar still does not move, check the steps below in order.

<!-- ARTICLE-BODY-BEGIN -->

## Start with the current release

Open the release page and install the current v3.0.5 wallet if you run an older version. Updates carry the network and connection fixes, and a fresh install replaces damaged program files. Before you install, close the wallet and take a backup with Wallet > File > Backup Wallet.

The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-update.md">MYCE WALLET update guide</a> shows how to keep your data while you replace the program. The release page in the myce-network GitHub account is the only official source for the installer.

## Check the clock and free disk space

The wallet relies on an accurate clock, so correct the system date and time and turn on automatic time sync in your operating system. Then check that the drive with the wallet data has free space for the chain. The MYCE chain stores all block data on your computer, so a nearly full drive stalls the sync.

Restart the computer after these checks, open the wallet again and give it a few minutes. If the connection returns, the sync resumes from its last stored block.

## Give the first sync time to finish

On the first run the wallet downloads the full chain, which is much slower than later syncs. Keep the computer switched on and the wallet open. Turning the machine off, sleeping it or closing the wallet interrupts the download and can make the sync start over.

While the sync runs, an empty balance is normal. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-balance-zero.md">MYCE WALLET balance zero guide</a> explains why the wallet shows zero until the chain data is complete.

## What a stuck sync means for staking

Staking needs a synced wallet because the stake minter cannot work without the current block height. If the minter does not start after the sync finishes, follow the <a href="https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-staking-not-working.md">MYCE WALLET staking fixes</a>. Running a current release and a complete sync solves most staking problems.

If none of these steps moves the progress bar, connect to a different network or restart your router. Then install the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">latest MYCE WALLET release</a> once more and watch the status line during the first minutes.

## FAQ

### How long does the first sync take?
It depends on your connection and computer. The first sync can run for a long time, so plan for it and keep the computer awake until the progress reaches the end.

### Does a new wallet sync faster?
Yes. Each new wallet on the same computer uses the chain data the wallet already stores, so it catches up much faster than the first sync.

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
- [MYCE WALLET update guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-update.md)
- [MYCE WALLET balance zero guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-balance-zero.md)
- [MYCE WALLET staking fixes](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-staking-not-working.md)
- [Install the current MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
