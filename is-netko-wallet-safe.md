![Netko Wallet safety assessment guide](assets/netko-wallet-guide-article-banner.png)

# Is Netko Wallet Safe? Open Source, Local Keys, No Custody

How the desktop wallet protects coins and where the risks remain.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


To judge the build yourself, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

Netko Wallet is open-source desktop software released under the MIT license. It stores private keys on your own computer in wallet.dat, with no account, no server and no custodian. Safety depends on getting the file from the official release page, verifying its SHA-256 hash, encrypting the wallet, and keeping backups offline. The code has had no third-party security audit.

<!-- ARTICLE-BODY-BEGIN -->

## What Netko Wallet Does Right for Security
Start with the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> and read its source on GitHub, including the MIT license. The wallet has no sign-up, no email and no cloud account, so no provider can freeze your coins or lose your keys. Your private keys never leave your computer during normal use. The full node validates the chain and broadcasts transactions itself.

## Where the Real Risks Sit
The main risks are on your side of the screen: a fake download, a weak passphrase, an unencrypted wallet.dat, a stolen laptop, or a phishing message asking for your file. Check every download with the <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-checksum.md">Netko Wallet checksum verification</a>.

Encrypt the wallet with the <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-encrypt.md">Netko Wallet encryption guide</a>. Back up wallet.dat offline and never send it to another person.

## What the Wallet Does Not Include
There has been no independent security audit of this codebase. Netko Wallet is a software wallet only and it does not connect to hardware wallets. It also has no insurance or chargeback. Treat the software as self-custody tools: the keys are yours, so the responsibility for storing them is yours too. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md">Netko Wallet download guide</a> lists the only official packages.

## Building a Personal Safety Routine
Update when a release lands, keep one encrypted backup on an offline drive, and store your passphrase apart from it. Use a dedicated computer account for the wallet if the machine is shared. Follow the full checklist step by step before you hold a large balance.

## FAQ

### Is Netko Wallet non-custodial?
Yes. Keys live in wallet.dat on your computer. No company holds funds for you.

### Has Netko Wallet been audited?
No third-party audit exists for this codebase. The source is open for review.

### Is it safe to store a large balance?
That depends on your backup and passphrase hygiene. Spread risk with offline backups and a strong passphrase.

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
- [Netko Wallet checksum verification](https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-checksum.md)
- [Netko Wallet encryption guide](https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-encrypt.md)
- [Netko Wallet download guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
