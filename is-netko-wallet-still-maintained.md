![Netko Wallet maintenance status guide](assets/netko-wallet-guide-article-banner.png)

# Is Netko Wallet Still Maintained? Release Status and Activity

Current release, recent fixes, and where to follow updates.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


To check the current files, <a href="https://github.com/netko-project/netko-wallet/releases/latest">get the latest Netko Wallet release</a>.

Netko Wallet is active. The current release is v1.0.0.4, following v1.0.0.3, and recent builds fixed the encryption freeze, the post-900,000 staking subsidy math, and a debug=creation crash. The source is public on the netko-project GitHub account with release tags you can check yourself. Release notes on the release page list every change.

<!-- ARTICLE-BODY-BEGIN -->

## Checking the Latest Release and Its Fixes
Open the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> and read the notes for v1.0.0.4. Recent versions repaired an encryption and decryption freeze, corrected the staking reward calculation for the era after block 900,000, and fixed a crash tied to debug=creation. If your wallet predates these changes, update.

## Following the Code on GitHub
The source lives on the <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-wallet-github.md">Netko Wallet GitHub repository</a> under the MIT license. Watch or star the repository to get release notifications, and compare the release tag with the version shown in Help, then About. Other netko-project repositories hold the seeder, the explorer and piNETfi.

## Reading the Signs of an Active Desktop Project
A maintained wallet keeps shipping builds that match the network: the staking reward change after block 900,000 needed a code fix, and the latest tags include it. The <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-update.md">Netko Wallet update guide</a> shows how to move to the current build without losing wallet.dat. Older builds still open, but they carry the fixed bugs.

## Installing the Current Build Today
Download the package for your system from the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md">Netko Wallet download page</a>, check the SHA-256 value, and install over the old app. Keep wallet.dat and netko.conf in place. Confirm the new version under Help, then About.

## FAQ

### What is the latest Netko Wallet version?
The current release tag is v1.0.0.4 for Windows, macOS and Linux.

### Are there release notes?
Yes. Each release page lists its changes, including the encryption freeze fix and staking math fix.

### Does the project still accept bug reports?
Use the issue tracker on the netko-project GitHub account with the version number and steps to reproduce.

<!-- ARTICLE-BODY-END -->

## How to install Netko Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe">netko-wallet-v1.0.0.4-win.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `fab85bacfb02dc4b89fb00e03f96ea058c460ac90621836bf84d05116d5bce5d`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg">netko-wallet-v1.0.0.4-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `827fba1b241bbdc233b0380fad3c729b72833f5df615e9f10f3de5335259bd7d`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip && unzip -o app.zip && chmod +x netko-qt && ./netko-qt
```

Manual install:
1. Download <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip">netko-wallet-v1.0.0.4-linux.zip</a>.
2. Extract the archive.
3. Run `netko-qt`.

Check the download: run the command below and compare the result with `d6e8d4ce0d7243f0bb87fbccba32480a01111edeea2a06f7341ebc93c62f75da`.

```bash
sha256sum app.zip
```


## Related guides
- [Netko Wallet update guide](https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-update.md)
- [Netko Wallet GitHub repository](https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-wallet-github.md)
- [Netko Wallet downloads](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
