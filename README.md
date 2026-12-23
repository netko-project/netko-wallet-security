![Netko Wallet security guides](assets/netko-wallet-download-staking-sync-safe-bootstrap-hub-banner.png)

# Netko Wallet Security Guides: Checksums, Scams and Wallet Safety

How to verify downloads, protect wallet.dat and keep the desktop wallet on the current release.

<p align="center"><a href="https://github.com/netko-project/netko-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


> Start with the current release from the official release page, then verify its SHA-256 value.

## What This Security Guide Set Solves

Netko Wallet is a self-custodial desktop wallet for Netko (NETKO). You hold the keys in a local wallet.dat file on your own computer. That design removes the custodian, and it moves the safety work to your side of the screen: choosing the real file, checking its hash, encrypting the wallet and keeping offline copies of the key file.

This hub collects the safety articles in one place. Some explain the security model, including the open source code, the MIT License and the fact that the codebase has no third-party audit. Others walk through checksum verification, antivirus warnings, fake download pages, a compromised computer, wallet passwords and project status. Each article starts with a direct answer, then gives the steps that match the current product. Nothing here asks you to share your passphrase or private key, and no article promises to recover lost coins.

## How to Use These Security Guides

Read the article for the situation in front of you and apply the first fix before you move on. For a new download, start with checksum verification and the antivirus explainer. For an existing wallet, start with encryption and wallet.dat backups. For a suspicious message or a lost password, read the scam warning and the password guide before you change anything. None of these guides asks for your passphrase, your private key or your wallet.dat file, and none of them can restore keys that no longer exist. The current Netko Wallet release is the first step for every technical fix on this hub, because it carries the encryption freeze fix and the corrected staking reward math.

## Guides by Safety Task

- <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/is-netko-wallet-safe.md">Is Netko Wallet safe</a> explains the open-source model, local keys and the risks that remain with the user.
- <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/is-netko-wallet-a-virus.md">Is Netko Wallet a virus</a> explains antivirus and SmartScreen warnings on a fresh desktop build.
- <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-checksum.md">Netko Wallet checksum guide</a> shows how to compare a file hash with the published SHA-256 value.
- <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-encrypt.md">Netko Wallet encryption guide</a> covers the wallet passphrase and the staking-only unlock option.
- <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-scam.md">Netko Wallet scam warning</a> lists the signs of fake download pages, lookalike files and request messages.
- <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-hacked.md">Netko Wallet hacked response</a> gives the order of steps after a computer or wallet is compromised.
- <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-password.md">Netko Wallet password guide</a> explains what the passphrase protects and what happens if it is forgotten.
- <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/is-netko-wallet-still-maintained.md">Is Netko Wallet still maintained</a> lists the current release, recent fixes and project activity.
- <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-update.md">Netko Wallet update guide</a> moves an existing installation to the current release without losing wallet.dat.

## Common Problems and Quick Fixes

| Symptom | First fix |
| --- | --- |
| Antivirus flags the installer | Confirm the file hash with the <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-checksum.md">Netko Wallet checksum guide</a>. |
| SmartScreen blocks the first launch | The <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/is-netko-wallet-a-virus.md">antivirus warning explainer</a> shows how to check the file first. |
| Password prompt rejects the passphrase | Read the <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-password.md">Netko Wallet password guide</a> before restoring any backup. |
| A message asks for your wallet.dat | Do not send the file; the <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-scam.md">scam warning article</a> explains why. |
| You suspect a compromised computer | Follow the <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-hacked.md">hacked wallet response steps</a> in order. |

## Questions People Ask

### Has Netko Wallet been audited?
No. There is no third-party security audit of this codebase, and the project states that plainly. The source is open under the MIT License for anyone to review.

### Is SmartScreen warning a sign of malware?
A newly built desktop binary can trigger the SmartScreen prompt. Check the file against the SHA-256 value on the release page before you choose More info and Run anyway.

### Does the wallet ever ask for a seed phrase?
No. Netko Wallet is a core-style desktop wallet; keys live in wallet.dat, not in a seed phrase. Never enter a recovery phrase or private key on any page or message.

### What should I do first after installing?
Encrypt the wallet with a strong passphrase and save two offline copies of wallet.dat. The backup guide on this account shows each data folder.

## About and License

These security guides are part of the netko-project account. Netko Wallet source code is open under the MIT License in the main repository; read the LICENSE file there for the full terms. Downloads, release notes and SHA-256 checksums always come from the <a href="https://github.com/netko-project/netko-wallet/releases/latest">Netko Wallet release page</a>.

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

