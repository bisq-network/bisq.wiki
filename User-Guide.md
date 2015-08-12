## Bitsquare User Guide
### Introduction
To give the community feedback about our development progress and to receive important feedback we release early alpha versions on a regular basis.  
 
In the current alpha version you can already exchange bitcoin against a national currency using the bitcoin testnet or regtest mode. The national currency transaction will be simulated in the way that the traders confirm the activities included in a typical national currency transfer (start bank transfer, confirm that money was received on the seller bank account).  

In [regtest mode](https://bitcoin.org/en/developer-examples#regtest-mode) you can run 2 local instances of Bitsquare to simulate a trade between them. In that mode you are not connected with other traders. Please visit our [user guide for regtest mode](https://github.com/bitsquare/bitsquare/wiki/How-to-use-Bitsquare-with-regtest) for more information about that test setup.

In [testnet mode](https://bitcoin.org/en/developer-examples#testnet) you can trade with other peers who are online.  Please use very small bitcoin amounts (0.001 BTC) for the offers to not use up the test coins too fast.  

If you want to find enough trading partners online for testing or need help join us at our regularly scheduled [Bitsquare WAN parties](https://github.com/bitsquare/bitsquare/wiki/Bitsquare-WAN-Parties). Sign up for our [mailinglist](https://groups.google.com/forum/#!forum/bitsquare) to receive a reminder email a bit closer to the event.

## Requirements
### Download Bitsquare
Download [the latest version](https://github.com/bitsquare/bitsquare/releases) of Bitsquare. We support all major operating systems.

### Bitcoin wallet
If you run Bitcoin Core in [testnet mode](https://bitcoin.org/en/developer-examples#testnet) please consider that the blockchain download might need a few hours. It is best to sync it up early than to miss a test session because you are out of sync with the testnet.

If you want to avoid the blockchain download you can use any other bitcoin wallet supporting testnet like that Android wallet: "[Bitcoin Wallet for Testnet](https://play.google.com/store/apps/details?id=de.schildbach.wallet_test&hl=de)". 

### Testnet coins
You can get free testnet coins at these faucets:
- http://tpfaucet.appspot.com/
- http://faucet.xeno-genesis.com/
- http://kuttler.eu/bitcoin/btc/faucet/
- http://testnet.bitcoin.peercoinfaucet.com/
- http://faucet.elbandi.net/

## Getting Started
### P2P network connection
You need to allow incoming TCP and UDP connections to port 7371 (7371 testnet, 7370 mainnet, 7372 regtest) from the bootstrapping nodes IP addresses 188.226.179.109, 52.24.144.42 and 52.11.125.194.

### Bitcoin network connection
You need to allow outgoing TCP connections to port 18333 for the [bitcoin testnet](https://en.bitcoin.it/wiki/FAQ#Networking).

## Use cases
You are able to browse offers, create offers, take other users offers and execute trades.
You need to fund your offers or trades and you can withdraw after a successful trade. 
As long as an offer is not taken by another trader you can remove the offer any time. Transaction history and trade history give a basic overview about past activities.
Many areas which are only partially or not implemented yet are greyed out.

Please visit this [demonstration video](https://bitsquare.io/software-demo) to see the application from both buyers and sellers perspectives (regtest mode was used for creating this video).

## Conceptual background
* Bitsquare uses **dedicated trade wallets** for every single trade instead of a global application wallet. The reason behind that design is to protect the traders privacy by avoiding coin merge.  

* Bitsquare uses a **security deposit** for both the bitcoin buyer and seller, that means that even if you want to buy bitcoin you need to deposit a small amount of bitcoin.  

* When you create an offer you only pay the offer fee at the time when the offer gets published. The security desposit will not leave your local wallet. It is reserved in your Bitsquare trading wallet for the case that a seller will take your offer, so the software can execute the deposit transaction without further interaction from your side.  
 
For more information please visit our [Whitepaper](https://bitsquare.io/whitepaper.pdf).

## Known issues
* **Testnet limitations**  
Confirmation time can be painfully long (usually 20 min.) on testnet. There is one situation in the trade process where the bitcoin buyer needs to wait for 1 block chain confirmation. All other transactions work with zero confirmations. Testnet has a different behaviour than mainnet and gives a more chaotic and unstable impression due the low difficulty and testing activities.

* **Known usability issues**  
The screen for paying in bitcoin will be changed. We have observed that for some users it is confusing that they have to deposit bitcoin from an external wallet when creating or taking an offer. The balance field is initially set to 0 BTC and as soon the payment is visible in the network it will display the amount transferred.  
Clicking on the address opens the default bitcoin application. If that is not your testnet wallet, you need to copy the address with the copy icon on the right.


 ## Bug reports
The application is under heavy development and many areas are not much tested yet. If you encounter problems or bugs please add an issue to our [Github issue tracker](https://github.com/bitsquare/bitsquare/issues/new). Alternatively you can send a mail to manfred [at] bitsquare [dot] io.
If you can attach the log file it make analyzing the issue much easier for us. You can find the log file in the application directory which is located at those locations:                                     
Mac OSX: /Users/<username>/Library/Application Support/Bitsquare/bitsquare.log  
Linux: /home/<username>/.Bitsquare/bitsquare.log  
Windows XP: C:\Documents and Settings\<username>\Application Data\Bitsquare\bitsquare.log  
Windows Vista, 7: %appdata%/Bitsquare/bitsquare.log   