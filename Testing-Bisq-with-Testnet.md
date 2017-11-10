### Notice
Testnet would be the perfect way to test Bisq while it is still in alpha.  
Unfortunately using Testnet can be very cumbersome as the Testnet is often used for experiments and stress tests causing highly unpredictable confirmation times. We have observed confirmation times of a few seconds up to hours.  
Also the required mining fee to get into a block was sometimes abnormal high (e.g. 0.02 BTC).

### Introduction
The test of Bisq will involve the simulation of national currencies (fiat) being exchanged for [testnet](https://bitcoin.org/en/developer-examples#testnet) (or regtest) bitcoins. These trade simulations require that:

1. Testnet bitcoins be traded in small amounts (0.001 BTC) in order to conserve testnet coins

2. To setup a dummy Fiat account for OKPay in the application's <Accounts> section. You can also use other payment methods including Altcoins, but to find trading peers you need to have the same payment method and currency selected. That is why we recommend to use OKPay, as they offer multiple currencies and makes it easier to find trading peers.

3. Bitcoin buyers confirm in the user interface (UI) that they've “sent” simulated fiat transfers (bank transfer, money wire, etc.)

4. Bitcoin sellers confirm in the UI that they've “received” the simulated fiat transfers 

5. Bitcoin buyers confirm when they've received one blockchain confirmation, which on the testnet can take up to 20 minutes

(Note: In [regtest mode](https://bitcoin.org/en/developer-examples#regtest-mode) you can run two local instances of Bisq to simulate a trade between them. In that mode you are not connected with other traders. Please visit our [user guide for regtest mode](https://github.com/bisq-network/exchange/wiki/How-to-use-Bisq-with-regtest-(advanced)) for more information about this advanced test setup.)

## Requirements
### 1. Download Bisq
Get [the latest version](https://github.com/bisq-network/exchange/releases) of Bisq, which supports all major operating systems.
If you have used an older version of Bisq you should remove the old application data directory to avoid conflicts due non compatible changes. If you have funds in your testnet wallet be sure to withdraw first your funds before installing the new version.
Location of the data directory:
**Mac OSX**: /Users/username/Library/Application Support/Bisq
**Linux**: /home/username/.Bisq
**Windows XP**: C:\Documents and Settings\username\Application Data\Bisq
**Windows Vista or 7**: %appdata%/Bisq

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

If you are unable to get testnet coins from a faucet, ping us on [our IRC channel](https://webchat.freenode.net/?channels=bisq) and we can send you a small amount.

## Getting Started
### Software Demo
Watch [this video](https://bitsquare.io/blog/bitsquare-v0-4-payment-methods-and-arbitrtion-system/) to view the Bisq application in action from both the buyer's and the seller's perspective. The video also covers important use cases and features.

### Bisq Network
Bisq use Tor to connect to other Bisq nodes and a local Tor Hidden Service to be reachable for other Bisq nodes. 
For the Bitcoin network you need to allow outgoing TCP connections to port 18333 for the [bitcoin testnet](https://en.bitcoin.it/wiki/FAQ#Networking).

## Background
Bisq uses [dedicated trade wallets](https://github.com/bisq-network/exchange/wiki/Dedicated-trade-wallets) for each individual trade, instead of a global application wallet.

Bisq requires a [security deposit](https://github.com/bisq-network/exchange/wiki/Security-deposit) of 0.1 BTC for both the bitcoin buyer and seller, which gets locked for the duration of the trade and will be fully returned after the trade has completed.

When you create an offer, you only pay the **offer fee** when the offer is published. If a seller takes your offer, the Bisq protocol creates a deposit transaction without manual interaction.

For more information please visit the [Bisq whitepaper](https://bisq.network/docs/exchange/whitepaper).

## Report Bugs
If you encounter problems or bugs, please add the issue to our [Github issue tracker](https://github.com/bisq-network/exchange/issues/new). Alternatively, you can send an email to manfred [at] bitsquare [dot] io. Kindly attach the log file, which makes analysis of the issue much easier for us. You can find the log file in these locations: 
                 
**Mac OSX**: /Users/user/Library/Application Support/Bisq/bitsquare.log  
**Linux**: /home/user/.local/share/Bisq/bitsquare.log  
**Windows XP**: C:\Documents and Settings\username\Application Data\Bisq\bitsquare.log  
**Windows Vista or 7**: %appdata%/Bisq/bitsquare.log   

## Want to help testing?
Sign up for our [mailing list](https://groups.google.com/forum/#!forum/bitsquare) to receive a reminder email when public testing sessions draws near.