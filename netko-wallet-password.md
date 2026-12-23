![Netko Wallet passphrase guide](assets/netko-wallet-guide-article-banner.png)

# Netko Wallet Password: Set, Change, and Never Lose It

How the passphrase works and what to do if you forgot it.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


To get the fixed passphrase flow, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

The Netko Wallet password is the passphrase you set with Settings, Encrypt Wallet. It encrypts wallet.dat on your computer and is never stored on a server. You choose it once and unlock with it after each restart. If you forget it, no reset exists and nobody can recover the keys without it. Store a written copy offline.

<!-- ARTICLE-BODY-BEGIN -->

## Setting a Passphrase That Holds Up
Use the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a>, open Settings, and choose Encrypt Wallet. Pick a phrase of four or more unrelated words plus a symbol and keep it different from any other password. Write it on paper, seal it, and keep it away from every copy of wallet.dat.

The <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-encrypt.md">Netko Wallet encryption guide</a> shows the full dialog and the staking-only unlock option.

## Changing or Removing the Passphrase
Unlock with the old passphrase, open Settings, and choose Change Passphrase to replace it. Removing encryption leaves the keys unprotected, so skip that step on a computer you share. If you move to a new computer, use the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-backup.md">Netko Wallet backup guide</a> to carry an encrypted copy across. Each change rewrites wallet.dat, so refresh the backup right after.

## What to Do If You Forgot the Passphrase
Try the exact phrase on the keyboard layout you used at setup, then ask where you stored the offline record. No support channel, developer or tool can reset the passphrase, because the file holds the only key. If you still have a second copy from before encryption, read the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-restore-without-seed.md">Netko Wallet recovery guide</a> to see which backups help. Do not send the file to anyone who claims they can crack it.

## Keeping the Passphrase and Backup Apart
Store the passphrase and wallet.dat in two separate places so one theft does not reveal both. A relative or safe deposit box can hold a sealed copy of the passphrase. Tell one trusted person where the backup and the passphrase live, not the passphrase itself. Refresh the backup whenever you change the passphrase or create a new address.

## FAQ

### Can the passphrase be reset?
No. The passphrase decrypts your keys locally, so there is no reset path.

### Is the passphrase the same as the wallet address?
No. The passphrase protects the file, while the address is a public value you share.

### How often should I change it?
Change it when you suspect exposure or when you move to a new machine, in the same step as a fresh backup.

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
- [Netko Wallet encryption guide](https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-encrypt.md)
- [Netko Wallet recovery guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-restore-without-seed.md)
- [Netko Wallet backup guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-backup.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
