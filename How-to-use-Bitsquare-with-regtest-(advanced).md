# How to test Bitsquare locally with regtest and two instances

## Introduction
You can test Bitsquare locally without any connection to the WAN side P2P network, and without another trading partner. Note that this method is intended for developers and technical users only.

Before testing Bitsquare in regtest mode, read the [user guide](https://github.com/bitsquare/bitsquare/wiki/User-Guide) to learn the setup process.

The regtest differs from the testnet and mainnet networks because it runs locally on your computer and is not connected to a P2P network. [Here](https://bitcoin.org/en/developer-examples#regtest-mode) is more information about the bitcoin regtest mode.

## Run Bitcoin Core in Regtest Mode
If you run Bitcoin Core in [regtest mode](https://bitcoin.org/en/developer-examples#regtest-mode) **you don't download any blockchain**. This makes the startup process quick.

To begin, navigate to the [bitcoin.config file](https://en.bitcoin.it/wiki/Running_Bitcoin#Bitcoin.conf_Configuration_File) and set regtest=1, or add -regtest as a program argument.  

On your first use, you need to create 101 blocks using `setgenerate true 101`. You can also create blocks on your own via the console inside Bitcoin Core. The command for creating a block is: `setgenerate true`.

Read [here](https://bitcoinj.github.io/testing) for more information.

## Running Two Bitsquare instances
The following need to be downloaded/installed to set up two Bitsquare instances:

* [Java](https://www.java.com/en/download/) (8u20 or better)

* The latest BootstrapNodeMain jar file: [BootstrapNodeMain.jar](https://github.com/bitsquare/bitsquare/releases)

The bootstrap node is needed for the bootstrap process in the local P2P network. It must be running before you start the Bitsquare application and Bitcoin Core. Run the BootstrapNodeMain with this command: `java -jar BootstrapNodeMain.jar`.

Then pass a list of program arguments to the two different instances. This instance features Alice as the bitcoin buyer:   
`--bitcoin.network=regtest --bootstrap.node.ip=127.0.0.1 --bootstrap.node.port=7372 --bootstrap.node.p2pId=12 --bootstrap.node.name=localhost --app.name=Bitsquare-Regtest-Alice`  

Instance for Bob as the bitcoin seller:  
`--bitcoin.network=regtest --bootstrap.node.ip=127.0.0.1 --bootstrap.node.port=7372 --bootstrap.node.p2pId=12 --bootstrap.node.name=localhost --app.name=Bitsquare-Regtest-Bob` 

The application will behave the same as in testnet mode, but you can now test from both the buyer's and seller's perspective on your local machine.