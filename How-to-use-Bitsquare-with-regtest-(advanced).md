# How to test Bitsquare locally with regtest and 2 instances

## Introduction
You can test Bitsquare also locally without any connection to the WAN side P2P network and without another trading partner.  

For general information please read our [user guide](https://github.com/bitsquare/bitsquare/wiki/User-Guide) first. That document describes the steps needed for the test setup. 

This guide is intended for developers and technical users only.

The regtest differs from the testnet (and mainnet) network as it runs locally on your computer and is not connected to a P2P network. [Here](https://bitcoin.org/en/developer-examples#regtest-mode) you can find more information about the bitcoin regtest mode.

## Run Bitcoin Core in regtest mode
If you run Bitcoin Core in [regtest mode](https://bitcoin.org/en/developer-examples#regtest-mode) **you don't download any blockchain**. So startup is very fast. 
To start with retest mode you need to edit the [bitcoin.config file](https://en.bitcoin.it/wiki/Running_Bitcoin#Bitcoin.conf_Configuration_File) and set regtest=1 or add -regtest as program argument.  

You can also create blocks on your own via the console inside Bitcoin Core. The command for creating a block is: `setgenerate true`  

For the first time you need to create 101 blocks with `setgenerate true 101`.

Read [here](https://bitcoinj.github.io/testing) for more information.

## Running 2 Bitsquare instances

* You need the have [Java](https://www.java.com/en/download/) (8u20 or better) installed.

* Download the latest BootstrapNodeMain jar file: [BootstrapNodeMain.jar](https://github.com/bitsquare/bitsquare/releases). 

* Run the BootstrapNodeMain: 
`java -jar BootstrapNodeMain.jar`  
The bootstrap node is needed for the bootstrap process in the local P2P network. It must be running before you start the Bitsquare application (as well as Bitcoin Core).

* You need to pass a list of program arguments to the 2 different instances.  
Instance for Alice as bitcoin buyer:   
`--bitcoin.network=regtest --bootstrap.node.ip=127.0.0.1 --bootstrap.node.port=7372 --bootstrap.node.p2pId=12 --bootstrap.node.name=localhost --app.name=Bitsquare-Regtest-Alice`  
Instance for Bob as bitcoin seller:  
`--bitcoin.network=regtest --bootstrap.node.ip=127.0.0.1 --bootstrap.node.port=7372 --bootstrap.node.p2pId=12 --bootstrap.node.name=localhost --app.name=Bitsquare-Regtest-Bob` 

The application behaves the same like in testnet mode, but you can now test from both buyers and sellers perspective on your local machine.