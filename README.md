![SuperCoin wallet companion app guide](assets/supercoin-wallet-proof-stake-app-banner.png)

# cryptography

Hashing and signature helper library used across the project tooling. The downloads below are the companion SuperCoin desktop wallet.

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.01.12

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`supercoin-wallet-v2.01.12-windows.exe`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`supercoin-wallet-v2.01.12-macos.dmg`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`supercoin-wallet-v2.01.12-linux.zip`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip) |


## What this repository does

cryptography is a small helper library in the SuperCoin-SUPER account. It wraps the hashing and signature routines that the project tooling needs, so a script calls one clear function instead of repeating the same low-level code. The library hashes data, builds and checks a signature, and encodes the result in the format the tooling expects. It is not a wallet, it does not store keys and it does not connect to a network. SuperCoin (SUPER) is a pure Proof-of-Stake cryptocurrency with its own blockchain, live since May 2014, and the official app for holding, sending and staking it is the SuperCoin-Qt desktop wallet. The download block on this page points to that companion app for Windows, macOS and Linux.

## Who uses it

Developers use the library when a tool has to produce a digest or verify a signature and the code should stay readable. Typical jobs are a release check that hashes a file, a build script that signs an artifact, or a test that confirms a signature validates. The library suits a project that wants the routines in one place with a stable function name. It does not replace a full crypto framework and it does not hold secrets. Keep private keys in the wallet or in a secret store, and let the library work on data you pass in. For anything a holder does with SUPER, the desktop wallet and the guides are the route, not this repository.

## Setup

The helpers are source files with no service to run. Clone the repository, open the folder and read the files before you import them into your project. Copy the helper you need into your own source tree or add the folder as a local dependency, then call the hash or signature function with the data you already hold. Pass data in, take the result out, and keep the input and output types obvious. Do not paste a private key into a file that a build script reads; if a routine needs a signer, leave that step to the user's wallet. Each helper carries a header comment with its input, its output and the failure case, so a reader knows what a call needs before running it.

## Contents

The repository keeps the helpers in a flat layout so the path in an import matches the file name. Each file is short and single purpose, with no build step and no package manager hook. A change stays small so a project that copied a helper can see the difference in one diff. The README you are reading is the index: it names the purpose of the folder and points to the companion app for anything that involves keys, staking or a balance. When a new helper is added, it follows the same shape: one job, one header comment, one clear result.

## Documentation and safety

Read the header comment in a helper before you copy it. Never commit a private key, a passphrase or a wallet file to a repository, including this one. Hash and signature routines protect data only when the key handling is right, so keep your signing keys apart from the code. For the desktop wallet that holds SUPER, install the current release from the download block above and follow the guides in the <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides">SuperCoin Wallet guides repository</a>. For the staking rules of the SuperCoin chain, see the <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides">SuperCoin staking guides repository</a>. The companion wallet lives in the <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet">SuperCoin Wallet repository</a>.

## How the helpers relate to the wallet

The download block above belongs to the SuperCoin Wallet desktop app, which is the official tool for SuperCoin (SUPER). The wallet ships its own key handling and signs transactions inside the app, so a holder never needs this library to send, stake or back up coins. The library serves the project's scripts and tools instead. That split is deliberate: a holder runs the wallet and follows the guides, and a developer keeps hashing and signature helpers in this repository. Never ask a holder to install a helper library to solve a wallet problem.

## Notes for a new contributor

Keep each helper short and single purpose. Add a header comment that names the input, the output and the failure case. Avoid hidden file or network calls inside a helper; pass the data in. Do not add a dependency unless the whole repository needs it. Do not add key storage to this library: keep signing material in the wallet. A change that touches more than one helper should explain why in the pull request. These rules keep the library readable for the next developer and keep the separation between helpers and the wallet clear.
