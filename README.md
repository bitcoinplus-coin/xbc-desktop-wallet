![Bitcoin Plus desktop wallet for Windows, macOS and Linux](assets/bitcoin-plus-desktop-wallet-staking-xbc-app-banner.png)

# Bitcoin Plus Desktop Wallet for XBC

Download the official Bitcoin Plus (XBC) desktop wallet for Windows, macOS and Linux. Release v2.8.4 stores your keys in wallet.dat, sends and receives XBC and stakes coins on the proof-of-stake network.

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |

## SHA-256 checksums
<!-- SHA256-BEGIN -->
| File | SHA-256 |
| --- | --- |
| [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) | `5c723d8ff9c1eb8defbc43c3e1737184decc5ac233253306ae3d2fa89f0d21c1` |
| [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) | `5667329569d553466ad7f2631e92ab213b8aa9d7d1e53cf8da0fc9b43e6fda31` |
| [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) | `31a6cdf880748d8a524245f2e7033d3f15787593ecb362c9a1aa352bff9f2e88` |
<!-- SHA256-END -->


> BitcoinPlus Core is open source under the MIT license, and its full source code lives in this repository.

## What the Bitcoin Plus desktop wallet does

Bitcoin Plus (XBC) is a proof-of-stake coin with a capped supply of 1,000,000 coins. This repository holds BitcoinPlus Core, the official desktop wallet for the network. The wallet is a full node client: it keeps your keys in wallet.dat on your own computer, stores the block chain data in the same data folder and connects to XBC peers to follow the chain.

The main window groups every task in one place. You create receiving addresses, send XBC to another address, read the transaction list and confirm balances after each block. While the wallet is online with unlocked, matured coins, the staking engine takes part in block creation under the 20% Proof-of-Stake rule. The network uses the X13 hashing algorithm and protection against 51% attacks.

Wallet encryption protects the keys on disk with a passphrase, and secure messages let two wallet users exchange encrypted notes. The same window carries the tools that keep a wallet healthy: the restore wizard, the staking status panel, transaction tools, the log viewer and the record export.

## Wallet tasks, step by step.

- **Download the right file.** The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-download-guide.md">Bitcoin Plus wallet download guide</a> lists the Windows .exe, macOS .dmg and Linux .tar.gz files from the official release and shows the checksum command for each one.
- **Finish the first setup.** The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-install-setup.md">Bitcoin Plus wallet setup checklist</a> walks through the first launch, the data folder and the first block sync.
- **Keep the wallet current.** The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-update-guide.md">Bitcoin Plus wallet update guide</a> explains how to move to the latest release and how to read the installed version on startup.
- **Back up wallet.dat.** The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-backup-guide.md">Bitcoin Plus wallet backup guide</a> covers File > Backup Wallet, the backupwallet command and where to keep the copy.
- **Restore after a crash.** The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-restore-guide.md">Bitcoin Plus wallet restore guide</a> covers the built-in restore wizard and how to bring a backup file back into a working wallet.
- **Send and receive XBC.** The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-send-xbc.md">guide to sending XBC</a> explains addresses, amounts and the fee field, and the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-receive-xbc.md">guide to receiving XBC</a> shows how a payment arrives and confirms.
- **Check a pending payment.** The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-transaction-pending.md">pending transaction guide</a> explains relay state, rebroadcast and rescan from the transaction menu.
- **Read your balance and history.** The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-balance.md">guide to checking your XBC balance</a> shows how confirmations, maturity and the CSV export change the numbers you see.
- **Fix startup and sync problems.** The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-sync.md">wallet sync troubleshooting guide</a> covers peer count and last block time, and the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-crash.md">crash and assertion error guide</a> covers the startup log and safe mode.
- **Stake on the network.** The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-guide.md">Bitcoin Plus staking guide</a> explains the 20% Proof-of-Stake rule, and the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-desktop-wallet.md">guide to staking XBC in the desktop wallet</a> gives the exact steps.
- **Protect the keys and spot fakes.** The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-seed-phrase-safety.md">seed phrase and private key safety rules</a> and the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-wallet-fake-download.md">fake download guide</a> cover the checks that keep your coins safe.

## Common problems and quick fixes

- **The wallet does not open.** Start with the current release from the download table above, then follow the startup log steps in the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-not-opening.md">wallet not opening guide</a>.
- **The window closes with an assertion error.** Back up wallet.dat first, then open the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-crash.md">crash and assertion error fix</a> for safe mode and the log viewer.
- **The wallet shows zero peers or stays behind.** The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-sync.md">wallet sync guide</a> walks through the peer diagnostics and the extra node field.
- **Staking stays off.** Coin maturity is the usual cause, and the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-not-working.md">staking not working guide</a> lists the checks in order.
- **A transaction stays unconfirmed.** Open the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-transaction-pending.md">pending transaction guide</a> and rebroadcast from the transaction menu.

## Questions people ask

### Is Bitcoin Plus a real open-source project?

Yes. The source code is public in this repository under the MIT license, and the release page carries all three installers with their SHA-256 values. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-project-status.md">project status guide</a> covers releases, roadmap and source code.

### Which file do I download for my system?

Windows users download bitcoinplus-wallet-v2.8.4-windows.exe, macOS users download the .dmg and Linux users download the .tar.gz archive. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-download-guide.md">download guide</a> shows each file in the table above.

### Does the wallet stake XBC?

Yes. Coins that are mature and sit in an unlocked, online wallet take part in staking under the 20% Proof-of-Stake rule. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-staking-desktop-wallet.md">staking steps</a> show where the status panel lives.

### Where is my wallet stored?

Your keys live in wallet.dat inside the Bitcoin Plus data folder. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-backup-guide.md">backup guide</a> explains how to make a copy and keep it safe.

## How to install Bitcoin Plus

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe">bitcoinplus-wallet-v2.8.4-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `5c723d8ff9c1eb8defbc43c3e1737184decc5ac233253306ae3d2fa89f0d21c1`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg">bitcoinplus-wallet-v2.8.4-mac.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `5667329569d553466ad7f2631e92ab213b8aa9d7d1e53cf8da0fc9b43e6fda31`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.tar.gz https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz && tar -xf app.tar.gz && chmod +x bitcoinplus-wallet && ./bitcoinplus-wallet
```

Manual install:
1. Download <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz">bitcoinplus-wallet-v2.8.4-linux64.tar.gz</a>.
2. Extract the archive.
3. Run `bitcoinplus-wallet`.

Check the download: run the command below and compare the result with `31a6cdf880748d8a524245f2e7033d3f15787593ecb362c9a1aa352bff9f2e88`.

```bash
sha256sum app.tar.gz
```


## About and license

BitcoinPlus Core is a community project that follows the Bitcoin Core codebase and carries its own network parameters: block times, 20% Proof-of-Stake, protection against 51% attacks and the X13 hashing algorithm. The source is open under the MIT license; the license file is COPYING and the copyright line credits The Bitcoin Core developers.

Network tools from the same account include the <a href="https://github.com/bitcoinplus-coin/bitcoinplus-seeder">Bitcoin Plus DNS seeder</a> and the <a href="https://github.com/bitcoinplus-coin/x13-hash">X13 hash library</a>. More guides live in <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet">Bitcoin Plus wallet guides</a>, <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking">Bitcoin Plus staking guides</a> and <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security">Bitcoin Plus security guides</a>.
