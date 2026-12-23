![Netko Wallet update guide](assets/netko-wallet-guide-article-banner.png)

# How to Update Netko Wallet Without Losing Your Keys

Back up wallet.dat, install over the old app, and confirm the version.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


For the newest build, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

To update Netko Wallet, close the app, copy wallet.dat to an offline drive, install the new release over the old application, and relaunch. Your data folder, keys and addresses stay the same. Check Help, then About for the new version, and let the node sync again. Node operators should update together so peers stay on the same chain.

<!-- ARTICLE-BODY-BEGIN -->

## Why Updating Matters on the Netko Network
The <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> carries fixes that older builds lack: the encryption and decryption freeze, the staking subsidy math after block 900,000, and a debug=creation crash. A node on an old build can also stall on newer blocks. Update before you troubleshoot any wallet fault.

## Backing Up Before the Update
Close the wallet and copy wallet.dat from the data directory to an encrypted USB drive. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-backup.md">Netko Wallet backup steps</a> list the folder for Windows, macOS and Linux. Keep the backup until the updated wallet syncs and shows your full balance.

## Installing the New Build Over the Old One
Run the installer for your platform, or extract the new Linux archive over the old folder. Do not delete the data directory. The installer replaces the program files and leaves wallet.dat, netko.conf and the chain data in place. For the files, use the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md">Netko Wallet download page</a> and check the hash before you run anything.

## Updating Together After the Staking Change
Nodes on the old staking math can report rewards that the current chain rejects after block 900,000. Read the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-staking-stopped-block-900000.md">Netko staking change after block 900,000</a> for the reward drop from 25 to 0.25 NETKO and how the fix works. On multi-node setups, upgrade every node in the same window so peers agree on the chain.

## FAQ

### Will the update replace my wallet.dat?
No. The installer updates program files. Your wallet stays in the data directory.

### Do I need to remove the old version first?
Not usually. Close it, keep the data folder, and install the new release over it.

### What if the wallet asks for a passphrase after updating?
It locks on restart by design. Enter the passphrase you set during encryption.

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
- [Netko Wallet downloads](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md)
- [Netko Wallet backup steps](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-backup.md)
- [Netko staking change after block 900,000](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-staking-stopped-block-900000.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
