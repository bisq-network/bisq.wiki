# How to test Bitsquare locally with regtest and 2 instances

## Introduction
You can test Bitsquare also locally without any connection to the WAN side P2P network and without another trading partner.  
For general information please read first our [user guide](https://github.com/bitsquare/bitsquare/wiki/User-Guide).  
In that document we will describe the additional steps needed for that test setup.  

The regtest differs from the testnet (and mainnet) network as it runs locally on your computer and is not connected to a P2P network. [Here](https://bitcoin.org/en/developer-examples#regtest-mode) you can find more infromation about the regtest mode.

## Run Bitcoin Core in regtest mode
If you run Bitcoin Core in [regtest mode](https://bitcoin.org/en/developer-examples#regtest-mode) **you don't download any blockchain**. So startup is very fast. 
To start with retest mode you need to edit the [bitcoin.config file](https://en.bitcoin.it/wiki/Running_Bitcoin#Bitcoin.conf_Configuration_File) and set regtest=1 or add -regtest as program argument.  
You can also create blocks on your own via the console inside Bitcoin Core. The command for crating a block is: `setgenerate true`  
For the first time you need to create 101 blocks with `setgenerate true 101`.  
Read [here](https://bitcoinj.github.io/testing) for more information.

## Running 2 Bitsquare instances

* You need the have [Java](https://www.java.com/en/download/) (8u20 or better) installed.

* Download the bootstrapNode jar file: [bitsquare-0.1.0-SNAPSHOT-bootstrapNode.jar](https://github.com/bitsquare/bitsquare/releases/download/v0.1.0-SNAPSHOT.1/bitsquare-0.1.0-SNAPSHOT-bootstrapNode.jar). 

* To run the bootstrapNode open the console, navigate to the download location and run it with: 
`java -jar bitsquare-0.1.0-SNAPSHOT-bootstrapNode.jar --node.name localhost`  
The bootstrap node is needed for the bootstrap process in the local P2P network.

* You need to pass a list of program arguments to the 2 different instances.
Instance for Alice as bitcoin buyer:  
`--app.name=Bitsquare-Alice --bootstrap.node.ip=127.0.0.1 --bootstrap.node.port=7366 --bootstrap.node.name=localhost --node.port=7367 --bitcoin.network=regtest`

Instance for Bob as bitcoin seller: 
`--app.name=Bitsquare-Bob --bootstrap.node.ip=127.0.0.1 --bootstrap.node.port=7366 --bootstrap.node.name=localhost --node.port=7368 --bitcoin.network=regtest`

You can use a shell script or bat file to make the startup more convenient.

Here is an example for windows:  
Create a plain text editor (like notepad) and create a bat file (e.g. alice.bat) in your Bitsquare installation folder. This contains the following:   
`start bitsquare.exe --app.name=Bitsquare-Alice --bootstrap.node.ip=127.0.0.1 --bootstrap.node.port=7366 --bootstrap.node.name=localhost --node.port=7367 --bitcoin.network=regtest`

For the second application instance (Bob) use that:   
`start bitsquare.exe --app.name=Bitsquare-Bob --bootstrap.node.ip=127.0.0.1 --bootstrap.node.port=7366 --bootstrap.node.name=localhost --node.port=7368 --bitcoin.network=regtest`

You can now startup the Bitsquare instances of Alice (Bitcoin buyer) and Bob (Bitcoin seller) from those bat files by simply double clicking them.

The application behaves the same like in testnet mode, but you can now test from both buyers and sellers perspective on your local machine.

