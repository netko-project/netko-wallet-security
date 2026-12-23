![Netko Wallet scam protection guide](assets/netko-wallet-guide-article-banner.png)

# Netko Wallet Scam Warning: Fake Wallets and Fake Support

Recognise the tricks that target Netko holders and stay out of them.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


For the only official files, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

Scams around Netko Wallet follow a few patterns: fake installers, fake support agents asking for wallet.dat, fake airdrops asking for a private key, and fake exchanges promising guaranteed returns. The real wallet is open source, asks for no private key sharing, has no seed phrase, and has no paid support that contacts you first.

<!-- ARTICLE-BODY-BEGIN -->

## How to Avoid a Fake Installer
Install Netko Wallet only from the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> page on GitHub.

Check every file with the <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-checksum.md">Netko Wallet checksum verification</a>. Ignore download links from Telegram, Discord, YouTube descriptions, sponsored search ads and strangers who offer a "latest version". A real release page never asks you to run a script, connect a wallet, or approve a transaction before you open the wallet.

## Scams That Ask for Your File or Keys
Netko Wallet has no seed phrase and no private key export that support needs. Anyone who asks for wallet.dat, your passphrase, a screenshot of your keys or remote access to your computer is attacking you. Real support does not exist as a chat account that messages first. Review the safety baseline in the <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/is-netko-wallet-safe.md">Netko Wallet safety guide</a> and keep your backups offline.

## Fake Exchanges and Fake Airdrops
Offers of free NETKO in exchange for sending coins first, or a new "Netko 2.0" token that wants your old wallet, are theft attempts. Netko coin launched in 2017 with no premine and no ICO, so no team giveaway needs your keys. Check the project sources on GitHub and treat every unsolicited reward as a warning. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md">Netko Wallet download guide</a> covers the official files and nothing else is required to run a wallet.

## What to Do If You Already Sent a File
Disconnect the computer from the internet, copy your backups to a safe drive, and move any remaining coins to a fresh wallet on a clean machine. If you shared a passphrase, assume the keys are exposed. Report the account or site to the platform that hosted it. Before you reinstall anything on the clean machine, verify the new download against the official release page.

## FAQ

### Does Netko Wallet run an airdrop that asks for keys?
No. No legitimate giveaway needs wallet.dat or a passphrase from you.

### Can a support chat unlock my wallet?
No. Nobody can unlock wallet.dat without your passphrase.

### How do I report a fake Netko site?
Report the URL to its host and to the search engine listing it, then warn others without sharing personal data.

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
- [Netko Wallet safety guide](https://github.com/netko-project/netko-wallet-security/blob/HEAD/is-netko-wallet-safe.md)
- [Netko Wallet checksum verification](https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-checksum.md)
- [Netko Wallet download guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
