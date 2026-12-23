![Clam Coin Wallet profile guide](assets/clam-coin-wallet-staking-profile-banner.png)

# Clam Coin Wallet

A desktop wallet for the CLAM proof-of-stake network, with guides for setup, claiming and staking.

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


## What Clam Coin Wallet does

Clam Coin Wallet is the desktop client for the CLAM network. It runs on Windows, macOS and Linux, keeps every key in wallet.dat inside the data directory and signs transactions on your own computer. There is no account, no hosted balance and no sign-in. The client stakes when the wallet is running, synced and unlocked: roughly once a minute the network selects one client to confirm the pending transactions, and that client receives 1 CLAM. A fresh install replays the chain from 2014, so a bootstrap.dat file and reachable peers shorten the first sync. The console exposes the keys and staking state the interface does not show, including importprivkey for an old key, importwalletdump for an exported wallet file and the reports that checkwallet and repairwallet produce. A copy of wallet.dat on an offline medium is the whole backup, and every guide repeats that the file comes before any change.

This account keeps the application, the older repository and three guide hubs in one place. Each hub holds the how-to articles for one job: running the wallet, claiming coins from 2014 keys and understanding staking and the coin. The command line companion is clamd, and older posts also write clamclient and clamqt for the same program. Every repository listed here uses the same website, the main repository, and the release page of the application is the single place that publishes current files with their SHA-256 values.

## Guides by need

| Need | Repository | Start with |
| --- | --- | --- |
| Install, sync and repair the wallet | clam-wallet-guides | <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-download.md">Clam Coin Wallet download for every platform</a> |
| Keep wallet.dat safe | clam-wallet-guides | <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-security.md">Clam Coin Wallet security guide</a> |
| Claim coins from a 2014 key | clam-claim-guides | <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/claim-clams.md">CLAM claiming from old keys procedure</a> |
| Import a key or wallet file | clam-claim-guides | <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-import-private-key.md">Clam Coin Wallet private key import guide</a> |
| Stake and read the reward rules | clam-staking-guides | <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-staking-guide.md">CLAM coin staking guide</a> |
| Understand the coin and its history | clam-staking-guides | <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-what-is.md">What CLAM coin is explained</a> |
| Download the application | clam-desktop-wallet | The release page of the application repository |

## How these guides fit together

The guides are split across three hubs so each one stays short enough to use on a single screen. clam-wallet-guides covers the client itself: download, install on each desktop, the first sync, the peer and file errors, and the backup and restore of wallet.dat. clam-claim-guides covers the 2014 distribution: eligibility, the export on the old chain, the console import and the checks for a claim that shows nothing. clam-staking-guides covers the reward rules, the unlock requirement, mature coins, the exchange history and the questions of trust. A reader with one problem opens one page, and every page starts with the short answer before the steps. Each hub also repeats the download table, so a reader who lands on a guide page reaches the installer for their platform without going back to the profile.

## Popular questions

### Which release should I install?

Install the current release from the release page of clam-desktop-wallet. Older tags named in forum posts are covered by the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-which-build.md">Clam Coin Wallet build comparison</a>, and the current release replaces them for every task.

### Can I check a CLAM balance without syncing?

No. The client reads balances from the chain on your disk, so the sync comes first. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-first-sync.md">Clam Coin Wallet first sync guide</a> explains why the chain on disk is the first requirement.

### Does Clam Coin Wallet use a seed phrase?

No. The keys live in wallet.dat, and the backup is a copy of that file. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-seed-phrase.md">Clam Coin Wallet seed phrase explained</a> page covers what this wallet uses instead.

### Why does the client show 0 connections?

The client found no peer to talk to. Your coins are unaffected, and the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-zero-connections.md">Clam Coin Wallet zero connections fix</a> adds one host through clam.conf.

### Which exchange holds CLAM?

No venue is recommended here. The <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-delisted-exchanges.md">CLAM delisted exchanges history</a> shows why an old listing proves nothing about today, and the <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-exchange-guide.md">CLAM coin exchange wallet preparation</a> guide covers the checks before a send.

## Repositories

clam-desktop-wallet is the Clam Coin Wallet application, and its release page publishes the Windows, macOS and Linux installers with their SHA-256 values.

clamcoin-project is this profile repository, and it keeps the map of the account in one page.

clamcoin-old is the older Clam Coin repository, kept for history while the current application lives in clam-desktop-wallet.

clam-wallet-guides is the guide hub for download, install, sync repair, wallet.dat backup and security on all three desktop platforms.

clam-claim-guides is the guide hub for claiming CLAM from 2014 Bitcoin, Litecoin and Dogecoin keys and for importing keys or wallet files locally.

clam-staking-guides is the guide hub for staking rewards, wallet unlock, mature coins, exchange history, the GitHub repository and the block explorer question.
