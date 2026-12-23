![Netko Wallet antivirus explainer](assets/netko-wallet-guide-article-banner.png)

# Is Netko Wallet a Virus? Antivirus Warnings Explained

Why scanners flag the wallet and how to verify the file.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


To check the file geometry against the source, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

Netko Wallet is not a virus. It is an open-source desktop wallet that mines no data and opens no remote access. Antivirus engines flag wallet software because it handles encryption and talks to the network. A warning alone does not prove the file is hostile. Confirm the download came from the official release page and that its SHA-256 hash matches.

<!-- ARTICLE-BODY-BEGIN -->

## Why Antivirus Tools Flag Wallet Software
Wallets store encrypted private keys and open network connections, and that behavior looks like malware to a scanner. Newly built unsigned binaries also start with low reputation. Begin from the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a>.

Compare the SHA-256 value with the <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-checksum.md">Netko Wallet checksum guide</a>, and inspect the source on GitHub if you want more proof.

## Telling a False Positive from a Fake Build
A warning on a file from the official release page with a matching hash is a heuristic flag on the same code the project publishes. A warning on a file from a Telegram group, video description or forum mirror is a reason to stop. Never disable your real-time protection for a download you cannot verify. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md">Netko Wallet download guide</a> lists the three official packages.

## Checking the Build Without Running It
Compare the file name and hash to the release page first. On Windows, upload the file to a multi-engine scan only if it came from the official release. Check that the release page links the source tag that matches your build. If someone sent you a file claiming to be Netko Wallet, treat it as a possible <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-scam.md">Netko Wallet scam</a> until the hash matches the official value.

## What Netko Wallet Does Not Do
The application does not ask for your email, does not request your private key, has no remote admin feature, and does not mine on your computer. Proof of stake is a wallet function that signs blocks with coins you already hold. If a program behaves differently from this list, close it and report the source.

## FAQ

### Could an antivirus quarantine break the wallet?
A quarantine removes the program file, not wallet.dat. Restore the hash-checked file or reinstall the current release.

### Should I add an antivirus exclusion?
Only for a file whose hash you verified. Never exclude the data folder.

### Does the wallet use my CPU to mine?
No. PoW mining is separate from the wallet. The wallet only runs the node and proof of stake.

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
- [Netko Wallet checksum guide](https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-checksum.md)
- [Netko Wallet download guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md)
- [Netko Wallet scam protection](https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-scam.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
