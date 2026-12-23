![Netko Wallet hacked response guide](assets/netko-wallet-guide-article-banner.png)

# Netko Wallet Hacked: Immediate Steps to Protect Remaining Coins

Isolate the machine, move funds to a clean wallet, and review access.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


For a clean reinstall, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

If you suspect your Netko Wallet was hacked, first disconnect the computer from the network, then check the explorer for outgoing transactions you did not send. If coins remain, create a new encrypted wallet on a clean machine, restore from a trusted backup there, and move the funds to a fresh address. Netko transactions cannot be reversed, so speed matters.

<!-- ARTICLE-BODY-BEGIN -->

## Securing the Computer and Checking the Damage
Unplug the network cable or turn off Wi-Fi, then open the public Netko explorer on another device to inspect your addresses. Start the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> from a clean machine, not from the suspect computer, when you need to move funds. If the wallet was unencrypted, anyone with wallet.dat could spend without a passphrase, so assume the file is exposed.

## Creating a New Wallet on a Clean Computer
On a computer that never touched a suspicious download, install the official release, create a new wallet, and set a fresh passphrase described in the <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-password.md">Netko Wallet passphrase guide</a>.

Restore only the backup you trust on that clean computer using the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-restore.md">Netko Wallet restore guide</a>, sync the node, then send the remaining coins to the new wallet's fresh address. Delete the old wallet from the compromised machine after the transfer confirms.

## If Passphrase or File Were Shared
A leaked passphrase lets an attacker unlock wallet.dat, so even an encrypted backup is at risk. Create the new wallet with a new passphrase that was never used before. Never reuse a passphrase from a chat, email or password leak. Review the baseline in the <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/is-netko-wallet-safe.md">Netko Wallet safety guide</a> and replace every file that sat on the suspect machine.

## What Cannot Be Done
Network transfers settle permanently, and there is no admin who can freeze or claw back coins. No legitimate service can recover stolen NETKO for an upfront fee; anyone who offers that is repeating the same scam. Report the incident to your local police and to the platform where the contact began.

## FAQ

### Can I reverse a stolen transaction?
No. Confirmed blockchain transactions are final. Immediate action focuses on coins that still remain.

### Should I tell anyone my passphrase to get help?
Never. Nobody legitimate needs the passphrase or wallet.dat.

### Is my seed phrase exposed?
Netko Wallet has no seed phrase. The file and passphrase are the secrets to protect.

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
- [Netko Wallet restore guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-restore.md)
- [Netko Wallet safety guide](https://github.com/netko-project/netko-wallet-security/blob/HEAD/is-netko-wallet-safe.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
