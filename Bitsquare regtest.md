# Bitsquare User Guide - regtest (regression test mode)

## About this guide

This guide is directed towards advanced users that want to execute trades in a local network without a second party.

##Download and install Bitsquare

* Download the latest Bitsquare installer for your operating system (Windows, OSX, Linux) from our releases page. Install as usual.
* Start Bitcoin Core in regtest mode (edit the bitcoin.conf file to ‘regtest=1’)

## Creating 2 Bitsquare instances

* You need the most recent version of Java which you can find [here](https://www.java.com/de/download/). Install it.

* Then you need to run this java app: bitsquare-0.1.0-SNAPSHOT-bootstrapNode.jar ADD LINK

* Open the command line interface. Navigate to your Bitsquare installation folder. 

* Execute the java file:  _java -jar bitsquare-0.1.0-SNAPSHOT-bootstrapNode.jar --node.name localhost_

* Use your favorite text editor to create startalice.bat in your Bitsquare installation folder. This has to contain the following:

start bitsquare.exe --app.name=Bitsquare-Alice --bootstrap.node.ip=127.0.0.1 --bootstrap.node.port=7366 --bootstrap.node.name=localhost --node.port=7367 --bitcoin.network=regtest

* Now do the same for Bob:

start bitsquare.exe --app.name=Bitsquare-Bob --bootstrap.node.ip=127.0.0.1 --bootstrap.node.port=7366 --bootstrap.node.name=localhost --node.port=7368 --bitcoin.network=regtest

Save and you’re all set. Doubleclick the .bat files to load two Bitsquare instances and trade with each other. All limitations from the testnet guide apply in regtest as well.

## Feedback

Should you find any errors in the guide, the application or have suggestions for improvement, please raise an issue[issue](https://github.com/bitsquare/bitsquare/issues/new?labels=%5Bdocs%5D) or send us an email[email](mailto:team@bitsquare.io?subject=User+Guide+feedback).



Version 0.1.0-SNAPSHOT (Alpha)
Last updated 2014-12-04 07:20:08 UTC
