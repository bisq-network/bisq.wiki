## Guide for testing Bitsquare
### Introduction
The test of Bitsquare's peer-to-peer currency trading network will involve the simulation of national currencies (fiat) being exchanged for [testnet](https://bitcoin.org/en/developer-examples#testnet) (or regtest) bitcoins. These trade simulations require that:

1. Testnet bitcoins be traded in small amounts (0.001 BTC) in order to conserve testnet coins

2. Bitcoin buyers confirm in the user interface (UI) that they've “sent” simulated fiat transfers (bank transfer, money wire, etc.)

3. Bitcoin sellers confirm in the UI that they've “received” the simulated fiat transfers 

4. Bitcoin buyers confirm when they've received one blockchain confirmation, which on the testnet can take up to 20 minutes

(Note: In [regtest mode](https://bitcoin.org/en/developer-examples#regtest-mode) you can run two local instances of Bitsquare to simulate a trade between them. In that mode you are not connected with other traders. Please visit our [user guide for regtest mode](https://github.com/bitsquare/bitsquare/wiki/How-to-use-Bitsquare-with-regtest) for more information about this advanced test setup.)

## Requirements
### 1. Download Bitsquare
Get [the latest version](https://github.com/bitsquare/bitsquare/releases) of Bitsquare, which supports all major operating systems.

### 2. Get a Bitcoin wallet
You'll need a Bitcoin wallet which supports the testnet, like Bitcoin Core. Note that if you run Bitcoin Core in [testnet mode](https://bitcoin.org/en/developer-examples#testnet), the blockchain download may take a few hours. 

If you want to avoid the blockchain download, you can use any other Bitcoin wallet which supports the testnet (like the Android wallet "[Bitcoin Wallet for Testnet](https://play.google.com/store/apps/details?id=de.schildbach.wallet_test&hl=de)"). 

### 3. Get Testnet Coins
Get free testnet bitcoins at the following faucets:
- [TPFaucet](http://tpfaucet.appspot.com/)
- [Xeno-Genesis](http://faucet.xeno-genesis.com/)
- [Kuttler](http://kuttler.eu/bitcoin/btc/faucet/)
- [Peercoin](http://testnet.bitcoin.peercoinfaucet.com/)
- [Elbandi](http://faucet.elbandi.net/)

If you are unable to get testnet coins from a faucet, ping us on [our IRC channel](https://webchat.freenode.net/?channels=bitsquare) and we can send you a small amount.

## Getting Started
### Software Demo
Watch [this video](https://bitsquare.io/blog/bitsquare-v0-4-payment-methods-and-arbitrtion-system/) to view the Bitsquare application in action from both the buyer's and the seller's perspective. The video also covers important use cases and features.

### Bitsquare Network Requirements
You need to allow incoming TCP and UDP connections to port 7371 (7371 testnet, 7370 mainnet, 7372 regtest). Allow these connections from the three bootstrapping nodes' IP addresses:
* 188.226.179.109
* 52.24.144.42
* 52.11.125.194

### Bitcoin Network Requirements
You need to allow outgoing TCP connections to port 18333 for the [bitcoin testnet](https://en.bitcoin.it/wiki/FAQ#Networking).

## Background
Bitsquare uses **dedicated trade wallets** for each individual trade, instead of a global application wallet.

Bitsquare requires a **security deposit** of 0.1 BTC for both the bitcoin buyer and seller, which gets locked for the duration of the trade and does not leave the individual trader's wallet.

When you create an offer, you only pay the **offer fee** when the offer is published. If a seller takes your offer, the Bitsquare protocol executes your deposit without the need for further interaction on your side.

For more information please visit the [Bitsquare whitepaper](https://bitsquare.io/whitepaper.pdf).

## Report Bugs
If you encounter problems or bugs, please add the issue to our [Github issue tracker](https://github.com/bitsquare/bitsquare/issues/new). Alternatively, you can send an email to manfred [at] bitsquare [dot] io. Kindly attach the log file, which makes analysis of the issue much easier for us. You can find the log file in these locations: 
                 
**Mac OSX**: /Users/username/Library/Application Support/Bitsquare/bitsquare.log  
**Linux**: /home/username/.Bitsquare/bitsquare.log  
**Windows XP**: C:\Documents and Settings\username\Application Data\Bitsquare\bitsquare.log  
**Windows Vista or 7**: %appdata%/Bitsquare/bitsquare.log   

## Want to Test?
Sign up for our [mailing list](https://groups.google.com/forum/#!forum/bitsquare) to receive a reminder email when the test draws near.