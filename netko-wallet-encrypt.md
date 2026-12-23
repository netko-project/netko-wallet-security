![Netko Wallet encryption guide](assets/netko-wallet-guide-article-banner.png)

# How to Encrypt Netko Wallet and Set a Passphrase

Protect wallet.dat with a passphrase before you deposit coins.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


For the fixed encryption flow on the current build, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

To encrypt Netko Wallet, open Settings and choose Encrypt Wallet, enter a strong passphrase twice, and confirm. The wallet re-encrypts wallet.dat, restarts, and asks for the passphrase to unlock. After that, unlocking for staking only lets you stake without exposing the keys for sending. Keep the passphrase offline; nobody can reset it.

<!-- ARTICLE-BODY-BEGIN -->

## Encrypting the Wallet Step by Step
Begin with the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a>, which includes the fix for the encryption freeze that older builds had. Back up wallet.dat first, then open Settings, choose Encrypt Wallet, and type the passphrase twice. Confirm the prompt, let the wallet restart, and unlock it once to test the passphrase you chose.

## Choosing a Passphrase You Can Keep
Use a long phrase of several unrelated words plus a number or symbol, and write it down on paper stored away from the computer. Do not reuse a password from email or an exchange. If you forget it, no recovery exists, so read the <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-password.md">Netko Wallet passphrase guide</a> before you confirm the dialog. A manager on the same machine is acceptable only if the passphrase can still be recovered without that machine.

## Unlocking for Staking Only
When the wallet asks for the passphrase, check the option to unlock for staking only if you want to stake. Then the key stays encrypted for spending, and a send action asks for the passphrase again. The wallet needs a synced node for staking, so check the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-backup.md">Netko Wallet backup guide</a> for saving the encrypted file after you turn staking on. Refresh the backup after the file changes.

## Changing the Passphrase Later
Unlock the wallet with the old passphrase, open Settings, and use Change Passphrase to set a new one. The wallet re-encrypts wallet.dat with the new phrase, so make a fresh backup right after. If the window stalls during encryption, read the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-freezes-when-encrypting.md">Netko Wallet encryption freeze fix</a>; the current release removes that problem.

## FAQ

### Can I recover a forgotten passphrase?
No. Netko Wallet has no reset, no hint and no recovery server. Only your offline record can help.

### Can I send coins while unlocked for staking only?
A send still asks for the passphrase. Unlock fully only for the moment you send.

### Is the passphrase stored in wallet.dat?
It is not stored as text. The keys are encrypted with a key derived from the passphrase.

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
- [Netko Wallet passphrase guide](https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-password.md)
- [Netko Wallet backup guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-backup.md)
- [Netko Wallet encryption freeze fix](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-freezes-when-encrypting.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
