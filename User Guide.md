# Bitsquare User Guide
## Welcome
Bitsquare is in alpha-stage at the moment. You will be able to test some basic functions in Bitcoin testnet and regtest environments. Bitsquare is not currently available on the mainnet.

Having trouble along the way? Don’t hesitate to [contact us](https://github.com/bitsquare/bitsquare#staying-in-touch) if you get stuck. Please join us @ #bitsquare-trading in IRC.

Thanks for your interest, we look forward to hearing from you!

# Requirements
To use Bitsquare requires you to have a functional Bitcoin Wallet and enough Bitcoin to complete basic processes like registration.

## Bitcoin wallet
At the moment Bitsquare client supports Bitcoin testnet and regtest only. So you should run Bitcoin Core in testnet mode as prerequisite (use program parameter (-testnet) or edit the bitcoin.conf file (testnet=1)). 

Alternatively you can use any bitcoin wallet supporting testnet mode e.g. The Android wallet "[Bitcoin Wallet for Testnet](https://play.google.com/store/apps/details?id=de.schildbach.wallet_test&hl=de)". This wallet is tested and working with Bitsquare.

You can find a user guide for regtest over here[here](https://github.com/bitsquare/bitsquare/wiki/Bitsquare-regtest). (Developers only)

Note that it might take some time to synchronize your Bitcoin Core wallet with testnet the first time. In testnet mode you’re connected to the network so you need two actors to be able complete trades.

You can acquire a couple of testnet coins at these faucets:
- http://tpfaucet.appspot.com/
- http://faucet.xeno-genesis.com/
- http://kuttler.eu/bitcoin/btc/faucet/
- http://testnet.bitcoin.peercoinfaucet.com/
- http://faucet.elbandi.net/

## Getting Started
### Download and Install Bitsquare

Download the latest Bitsquare installer for your operating system from our [releases page](https://github.com/bitsquare/bitsquare/releases). Install as usual.

### P2P Network Connection

To use Bitsquare client you need UPnP to be enabled or Manual Port Forwarding to be set up, to connect to the network.

When your client doesn’t connect on startup, check your router settings to see if UPnP is enabled. Enable if necessary. Try again.

With UPnP enabled you can simply launch Bitsquare from your operating system’s application menu. 
Alternatively you can set up Manual Port Forwarding by following [this guide](https://github.com/bitsquare/bitsquare/wiki/How-to-setup-port-forwarding).

## User Interface

Once the splash screen is gone, you are connected to the P2P network and you see the applications UI.
It should be self-explanatory and when come across unclear situations, please [contact us](https://github.com/bitsquare/bitsquare#staying-in-touch). 

You should be able to create offers, take other users offers and execute trades.

[Here](https://vimeo.com/113557042) is a video where you can have a look at basic use cases. The clip is shot in regtest environment. There’s a tutorial of how to set that up [here](https://github.com/bitsquare/bitsquare/wiki/How-to-use-Bitsquare-with-regtest).

## Issues

In the following you can learn about known problems and restrictions. We want to provide some background to the concepts we use and restrictions that are either caused by the state of development or by the nature of the current testing situation:
-	**Known restrictions from testing situations:** Testnet limitations: Testnet has a high rate of orphaned blocks and confirmation times can be painfully long. Take that into account when testing.

-	**Known restrictions from development state:**
Both trading parties need to stay connected to the network until a trade is completed. Otherwise the trade is broken and cannot be finished. 

-	**Known usability issues:**
Relay mode is planned for upcoming releases to avoid connectivity issues.