![Netko Wallet checksum verification guide](assets/netko-wallet-guide-article-banner.png)

# Netko Wallet SHA-256 Checksum: How to Verify Your Download

Compare the file hash with the release page in three commands.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


For the official hash list, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

Every Netko Wallet release page lists a SHA-256 value for each file. Compute the hash of the file you downloaded, then compare it character by character with the release page. If the two values match, the file is identical to the published build. If they differ, delete the file and download it again from the release page.

<!-- ARTICLE-BODY-BEGIN -->

## Getting the Release and Official Hash Values
Open the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> page and copy the SHA-256 value next to your platform's file. Keep the browser on that page while you work. Do not use a hash value posted in a chat, forum reply or video description, even if it looks similar. The official value is the one on the release page for the exact file you downloaded.

## Computing and Comparing the SHA-256 Value
Open a terminal in the folder that holds the download and run the command for your system. PowerShell on Windows uses Get-FileHash -Algorithm SHA256 netko-wallet-v1.0.0.4-win.exe. macOS uses shasum -a 256 netko-wallet-v1.0.0.4-macos.dmg. Linux uses sha256sum netko-wallet-v1.0.0.4-linux.zip. The output is one long hexadecimal string. Compare it with the release page value in full; a match means the file is unchanged.

The release page for v1.0.0.4 publishes these values:

| File | SHA-256 |
| --- | --- |
| netko-wallet-v1.0.0.4-win.exe | fab85bacfb02dc4b89fb00e03f96ea058c460ac90621836bf84d05116d5bce5d |
| netko-wallet-v1.0.0.4-macos.dmg | 827fba1b241bbdc233b0380fad3c729b72833f5df615e9f10f3de5335259bd7d |
| netko-wallet-v1.0.0.4-linux.zip | d6e8d4ce0d7243f0bb87fbccba32480a01111edeea2a06f7341ebc93c62f75da |

## What to Do When the Hash Does Not Match
A mismatch means the file on disk differs from the published build, so stop and delete it. Download again from the release page over a known connection, then re-run the command. If the value still differs, do not run the file. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md">Netko Wallet download guide</a> lists the exact file names and platforms. Never accept a replacement file from a helper who offers to fix the hash for you.

## Re-checking After You Share the Wallet File
The same test works before you move an installer to another computer. If a friend cannot reproduce the release-page hash, they may have a partial download or the wrong file. The <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/is-netko-wallet-safe.md">Netko Wallet safety guide</a> explains what the hash proves about the build and what it does not cover.

## FAQ

### Which hash does Netko Wallet use?
The release page publishes SHA-256 values for the Windows, macOS and Linux files.

### What if the hash page is unreachable?
Wait and retry the official release page. Never substitute a value from a third party.

### Does the hash prove the wallet is bug-free?
No. It proves the file matches the published build, not that the code has no flaws.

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
- [Netko Wallet download guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md)
- [Netko Wallet safety guide](https://github.com/netko-project/netko-wallet-security/blob/HEAD/is-netko-wallet-safe.md)
- [Netko Wallet scam protection](https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-scam.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
