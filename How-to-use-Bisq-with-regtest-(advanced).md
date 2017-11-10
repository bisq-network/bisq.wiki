# How to test Bisq locally with regtest and two instances

## Introduction
You can test Bisq locally without any connection to the Tor bases P2P network, and without another trading partner. Note that this method is intended for developers and technical users only.

Before testing Bisq in regtest mode, read the [user guide](https://github.com/bisq-network/exchange/wiki/How-to-prepare-your-Bisq-source-code-for-regtest-mode) to learn about the basic setup process.

The regtest differs from the testnet and mainnet networks because it runs a local Bitcoin network on your computer. You can find more information about the bitcoin regtest mode [here](https://bitcoin.org/en/developer-examples#regtest-mode).

**You also need to change some lines in the source code of Bisq. Therefore you need to compile the code from source. Just read [this](https://github.com/bisq-network/exchange/wiki/How-to-prepare-your-Bisq-source-code-for-regtest-mode) article for more info.**

## Run Bitcoin Core in Regtest Mode
If you run Bitcoin Core in [regtest mode](https://bitcoin.org/en/developer-examples#regtest-mode) **you don't download any blockchain**. This makes the startup process quick.

To begin, navigate to the [bitcoin.config file](https://en.bitcoin.it/wiki/Running_Bitcoin#Bitcoin.conf_Configuration_File) and set regtest=1, or add -regtest as a program argument when starting the Bitcoin Core binary.  

On your first use, you need to create 101 blocks using `generate 101` via the console inside Bitcoin Core. The command for creating a single block is: `generate 1`. That will be needed to get a blockchain confirmation during the trade process.

Read [here](https://bitcoinj.github.io/testing) for more information.

## Running Two Bisq Instances
The following need to be downloaded/installed to set up two Bisq instances:

* [Java](https://www.java.com/en/download/) (8u20 or better)

* The latest SeedNode jar file: [SeedNode.jar](https://github.com/bisq-network/exchange/releases)

The SeedNode is needed for the bootstrap process in the P2P network. It must be running before you start the Bisq application. Run the SeedNode.jar with the command: `java -jar SeedNode.jar --baseCurrencyNetwork=BTC_REGTEST --nodePort 2222 --useLocalhost true`.

Before starting the trade instances you also need to set up an arbitrator. Activate the acceptance of developer keys by setting `USE_DEV_PRIVILEGE_KEYS = true` in [DevEnv.java](https://github.com/bisq-network/exchange/blob/master/common/src/main/java/io/bisq/common/app/DevEnv.java). Pass the following list of program arguments to the application instance to create the arbitrator:  
`--baseCurrencyNetwork=BTC_REGTEST --bitcoinRegtestHost localhost --btcNodes localhost:18444 --nodePort 2001 --seedNodes=localhost:2222 --useLocalhost true --appName Bitsquare-Regtest-Arbitrator`

Once the arbitrator instance is created, click the menu button "Account", press Ctrl+R or Cmd+R to reveal the hidden "Arbitrator Registration" tab and select it. Here the user enters his private invitation key. Use the testing key (which is usually commented out in code): ``6ac43ea1df2a290c1c8391736aa42e4339c5cb4f110ff0257a13b63211977b7a``. Select your preferred language to complete the arbitrator registration. Then you can close the instance and proceed to create the trader instances (see below), which will auto-select your registered arbitrator (provided a matching language is defined).

This instance features Alice as the bitcoin buyer:    
`--baseCurrencyNetwork=BTC_REGTEST --bitcoinRegtestHost localhost --btcNodes localhost:18444 --nodePort 2002 --seedNodes=localhost:2222 --useLocalhost true --appName Bitsquare-Regtest-Alice`  

Instance for Bob as the bitcoin seller:   
`--baseCurrencyNetwork=BTC_REGTEST --bitcoinRegtestHost localhost --btcNodes localhost:18444 --nodePort 2003 --seedNodes=localhost:2222 --useLocalhost true --appName Bitsquare-Regtest-Bob` 

With that setup you can do trades in regtest mode in localhost environment (not over Tor and therefor the startup is faster) and test from both the buyer's and seller's perspective on your local machine. Please remember to generate a new block in the Bitcoin Core console after taking an offer.

## Open a dispute
If you want to test arbitration locally you need to navigate to the Portfolio/Open Trades tab and press `Ctrl+o` or `Cmd+o` to manually open a dispute.