Here is a quick summary of the steps you need to do to make testing Bitsquare more comfortable.
## Basic setup
### Run Bitcoin Core in regtest mode
You can run Bitcoin Core in [regtest mode](https://bitcoin.org/en/developer-examples#regtest-mode) so **you don't download the huge mainnet blockchain**. Bitcoin Core starts up fast in that mode and the disc space needed is very limited.  

To start with retest mode you need to edit the [bitcoin.config file](https://en.bitcoin.it/wiki/Running_Bitcoin#Bitcoin.conf_Configuration_File) and set `regtest=1` or add `-regtest` as program argument.  

### Join own private regnet network (UPDATE: node not running at the moment):
Additionally you should add `connect=188.226.179.109:18444` to connect to a regtest node running on a Bitcoin server. That setup makes it possible to transfer Bitcoin between different local regtest clients as **we create our own private testnet**.  

Using the official Bitcoin testnet is of course also possible, but has the disadvantage that it takes up to 20 min. to get a block confirmed, which makes testing very time consuming. 
Using a localhose only regtest mode is also possible but that prevents you from trading with peers on other machines.  

### Create a new block:
Open the console inside Bitcoin Core (Help -> Debug Window -> Console) and enter `setgenerate true` to create a new block.  

For the first time you need to create 101 blocks with `setgenerate true 101` to be able to spend coins because of the needed coin maturity of 100 blocks for mined coins to be spendable.
Note, that if you have used regtest before it might be that your local blockchain becomes an orphan blockchain. Simply delete your regtest directory inside your data directory or create new blocks until you have enough to spend.

### Summary:
Here is the complete bitcoin.config:  
`regtest=1`  
`connect=188.226.179.109:18444`

Generate a new block:
`setgenerate true 1`

## Advanced topics
#### Running multiple local Bitsquare clients
If you want to test the trade process with 2 local Bitsquare clients to see both sides, you need to set the ```--app.name``` program argument and append that when starting Bitsquare from the console:

`Bitsquare --app.name=Bitsquare_Alice`  
`Bitsquare --app.name=Bitsquare_Bob`

There is a known issue when both clients are connected with port forwarding that the DHT operations are not working correctly. As that problem appears only for that special test setup it will probably not get fixed soon. If you run into that just disable UPnP in your router or in the Bitsquare app (settings/network) so you get connected with relay mode. 

#### Using testnet or mainnet
If you want to use the testnet or mainnet you need to add the``--bitcoin.network` program argument:

`Bitsquare --bitcoin.network=testnet`  
Using mainnet with real money is of course not recommended at all at that point of development. The software is **not ready for usage with real money** yet! 
Also note that the different networks are separated in the DHT, so offers published in testnet are not visible on the regtest network.

#### Enable UPnP in your router if possible
If you get connected with relay mode you might check if you can enable UPnP in your routers admin page.
If not, no worry, relay mode is fully functional, it just does not fully facilitate the potential of P2P networks if many nodes are connected with relay mode (where any other well connected node is your relay node).  
Alternatively you can setup also manual portforwarding as described [here](https://github.com/bitsquare/bitsquare/wiki/How-to-setup-port-forwarding).
