## Guilde for testing Bitsquare
### Introduction
In the testing phase the Bitcoin side is limited to testnet (or regtest).

In [testnet mode](https://bitcoin.org/en/developer-examples#testnet) you can trade with other peers who are online.  Please use very small bitcoin amounts (0.001 BTC) for the offers to not use up the test coins too fast.  

If you want to find enough trading partners online for testing or need help join us at our regularly scheduled [Bitsquare WAN parties](https://github.com/bitsquare/bitsquare/wiki/Bitsquare-WAN-Parties). Sign up for our [mailinglist](https://groups.google.com/forum/#!forum/bitsquare) to receive a reminder email a bit closer to the event.

The national currency (Fiat) transaction will be simulated in the way that the traders simply confirm the expected activity in the UI. In case of the bitcoin buyer he needs to confirm that he has started the Fiat transfer, in case of the seller that he has received the money on his payment account.  

In [regtest mode](https://bitcoin.org/en/developer-examples#regtest-mode) you can run 2 local instances of Bitsquare to simulate a trade between them. In that mode you are not connected with other traders. Please visit our [user guide for regtest mode](https://github.com/bitsquare/bitsquare/wiki/How-to-use-Bitsquare-with-regtest) for more information about that advanced test setup.


## Requirements
### Download Bitsquare
Download [the latest version](https://github.com/bitsquare/bitsquare/releases) of Bitsquare. We support all major operating systems.

### Bitcoin wallet
If you run Bitcoin Core in [testnet mode](https://bitcoin.org/en/developer-examples#testnet) please consider that the blockchain download might need a few hours.

If you want to avoid the blockchain download you can use any other bitcoin wallet supporting testnet like that Android wallet: "[Bitcoin Wallet for Testnet](https://play.google.com/store/apps/details?id=de.schildbach.wallet_test&hl=de)". 

### Testnet coins
You can get free testnet coins at these faucets:
- http://tpfaucet.appspot.com/
- http://faucet.xeno-genesis.com/
- http://kuttler.eu/bitcoin/btc/faucet/
- http://testnet.bitcoin.peercoinfaucet.com/
- http://faucet.elbandi.net/

If you cannot make it to collect coins, ping us on our IRC channel (https://webchat.freenode.net/?channels=bitsquare) we can send you a small amount.


## Getting Started
### P2P network connection
You need to allow incoming TCP and UDP connections to port 7371 (7371 testnet, 7370 mainnet, 7372 regtest) from the bootstrapping nodes IP addresses 188.226.179.109, 52.24.144.42 and 52.11.125.194.

### Bitcoin network connection
You need to allow outgoing TCP connections to port 18333 for the [bitcoin testnet](https://en.bitcoin.it/wiki/FAQ#Networking).

## Software overview
Please visit this [video](https://bitsquare.io/blog/bitsquare-v0-4-payment-methods-and-arbitrtion-system/) to see the application from both buyers and sellers perspectives and the most important use cases and features.

## Conceptual background
* Bitsquare uses **dedicated trade wallets** for every single trade instead of a global application wallet. The reason behind that design is to protect the traders privacy by avoiding coin merge.  

* Bitsquare uses a **security deposit** of 0.1 BTC for both the bitcoin buyer and seller, that means that even if you want to buy bitcoin you need to deposit a small amount of bitcoin.  

* When you create an offer you only pay the offer fee at the time when the offer gets published. The security desposit will not leave your local wallet but will be locked. It is reserved in your Bitsquare trading wallet for the case that a seller will take your offer, so the software can execute the deposit transaction without further interaction from your side.  
 
For more information please visit our [Whitepaper](https://bitsquare.io/whitepaper.pdf).

## Comments to Testnet
Confirmation time are often very different on testnet (from seconds up to 20 min.). There is one situation in the trade process where the bitcoin buyer needs to wait for 1 block chain confirmation. All other transactions are zero confirmation transactions.

## Bug reports
If you encounter problems or bugs please add an issue to our [Github issue tracker](https://github.com/bitsquare/bitsquare/issues/new). Alternatively you can send a mail to manfred [at] bitsquare [dot] io.
If you can attach the log file it make analyzing the issue much easier for us. You can find the log file in the application directory which is located at those locations:                                     
Mac OSX: /Users/username/Library/Application Support/Bitsquare/bitsquare.log  
Linux: /home/username/.Bitsquare/bitsquare.log  
Windows XP: C:\Documents and Settings\username\Application Data\Bitsquare\bitsquare.log  
Windows Vista, 7: %appdata%/Bitsquare/bitsquare.log   