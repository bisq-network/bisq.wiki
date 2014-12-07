## Bitsquare User Guide
### Welcome
Bitsquare is under development but available for alpha testing. You will be able to test the basic use cases with the Bitcoin testnet or regtest environments. 
In testnet you can execute trades with other users (if they are online).
In [regtest mode]https://bitcoin.org/en/developer-examples#regtest-mode) you can run local instances of Bitsquare to simulate a trade between them. You are not connected with other traders. Please visit our 
[user guide for regtest mode](https://github.com/bitsquare/bitsquare/wiki/Bitsquare-regtest) for more information.

Having trouble along the way? Don’t hesitate to [contact us](https://github.com/bitsquare/bitsquare#staying-in-touch) if you need help or want to give us feedback. 
To join us for a testing session at our regulary scheduled **Bitsquare WAN parties** please check out our [Mailinglist](https://groups.google.com/forum/#!forum/bitsquare).

## Requirements
### Download Bitsquare
Download [here](https://github.com/bitsquare/bitsquare/releases) the latest version of Bitsquare. We support all major operating systems.

### Bitcoin wallet
If you run Bitcoin Core in [testnet mode](https://bitcoin.org/en/developer-examples#testnet) please consider that the blockchain download might need a few hours.

If you want to avoid the blockchain download you can use any other bitcoin wallet supporting testnet like that Android wallet: "[Bitcoin Wallet for Testnet](https://play.google.com/store/apps/details?id=de.schildbach.wallet_test&hl=de)". 

### Free testnet coins
You can get free testnet coins at these faucets:
- http://tpfaucet.appspot.com/
- http://faucet.xeno-genesis.com/
- http://kuttler.eu/bitcoin/btc/faucet/
- http://testnet.bitcoin.peercoinfaucet.com/
- http://faucet.elbandi.net/

## Getting Started
### P2P Network Connection

At the moment Bitsquare's P2P network only works if you have either UPnP enabled in your router or if you setup a manual port forwarding. In upcoming releases it will work for other network environments as well.
If you get at the startup an error displayed that you cannot connect with UPnP, then you need to access your router and check if UpNP is enabled, and if so setup manual port forwarding. 
[Here](https://github.com/bitsquare/bitsquare/wiki/How-to-setup-port-forwarding) you find more help for setting up manual port forwarding.

## Use cases
You are able to create offers, take other users offers and execute trades.
You need to fund your offers or trades and you can withdraw after a sucessful trade. 
As long a offer is not taken by another trader you can remove the offer any time. Transaction history and trade history give a basiv overview about the past activities.
Many areas which are only partially or not implemmented yet are greyed out.

If you have troubles please visit that [demonstration video](https://bitsquare.io/software-demo).

## Conceptual background
Bitsquare use dedicated trade wallets for every single trade and not a global application wallet. The reason behind that design is to protect privacy. 
Bitsquare use a security deposit for both the bitcoin buyer and seller, so also if you want to buy bitcoin you need to pay in a small amount of bitcoin. 
When you create an offer you only pay the offer fee at the time when the offer gets published. The security desposit will be reserved in your Bitsquare trading wallet for the case that a seller will take your offer, so the software can execute the deposit transaction without further interaction form your side.
For more information please visit our [Whitepaper](https://bitsquare.io/whitepaper.pdf).


## Known issues

-	**Testnet limitations:** 
Confirmation time can be painfully long (usually 20 min.) on testnet. There is one situation in the trade process where the bitcoin buyer need to wait for 1 block chain confirmation. All other transactions works with zero confirmation. Testnet has a different behaviour as mainnet and gives a more chaotic and unstable impression due the low difficulty.

-	**Known restrictions from development state:**
There is currently only 1 of 2 trade variants implemented: The bitcoin buyer creates the offer and the seller takes the offer. The case that the seller creates and offer and the buyer takes an offer will be implemented in upcoming milestones.  
Both trading parties need to be online until a trade is completed otherwise the trade cannot be completed. 
If a trade is 

-	**Known usability issues:**
We have observed that for some users it is confusing that they have to pay in bitcoin from an external wallet when creating or takeing an offer. The balance field is initially set to 0 BTC and as soon the payment is visible in the network it will display the amount transferred. Clicking on the address opens the defualt bitcoin application. If that is not your testnet wallet, you need to copy the address by the copy icon on the right.
