The Bitsquare application supports different network connection modes:
* Direct Mode: you are fully visible to the outside network
* Automatic Port Forwarding (via UPnP or NAT PMP) OR Manual Port Forwarding: you are behind a NAT
* Relay Mode: you are not visible to the outside, and you open a TCP connection to a well-connected node (used as relay)

Those modes have fall-back mechanisms – if one mode fails, the next is tried.

If Automatic Port Forwarding fails, you will be connected with relay mode, which will cause some performance drawbacks. If you have access to your router settings, you can set up Port Forwarding manually (or enable UPnP if it had been disabled). 

## Manually Enable Port Forwarding 

To enable Port Forwarding manually, do the following:

1. Open your router (typically at http://192.168.1.1 or http://192.168.0.1) and go to NAT/Virtual servers (port forwarding,...)

2. Add port 7371 if using testnet, 7370 for mainnet, and 7372 for regtest. Add to all port fields (internal, external, TCP, UDP)

3. Set protocol to both TCP and UDP ("TCP/UDP")

4. Use your computer's IP address within your LAN as the Server IP address (192.168.1.*)

5. Select the correct interface 

6. Add the following program arguments when you start the Bitsquare application:

      --node.port=7371 --node.useManualPortForwarding=true  (7371 is for testnet)

(Note: Every router is different. Please consult the manual for your router if these instructions don't match your router's interface.)

## Port Forwarding Router Interface Examples

Here are two examples of what the settings could look like in your router menu:  

### Example #1

![](https://www.bitsquare.io/images/portforwarding_example.png)

### Example #2

![](http://i.imgur.com/Dqm6qQu.png)