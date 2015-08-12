The Bitsquare application supports different network connection modes:
* direct mode (you are fully visible to the outside network)
* automatic port forwarding (via UPnP or NAT PMP) OR manual port forwarding (you are behind a NAT)
* relay mode (you are not visible to the outside and a open TCP connection to a well connected node is used as relay)

Those modes have a fallbacks mechanism, so if one mode fails it tries the next.
If automatic port forwarding fails you get connected with relay mode. That has some performance drawbacks. If you have access to your router settings you can easily setup port forwarding manually (or enable UPnP if it was disabled). 

## Enable Port Forwarding Manually

To enable port forwarding manually please follow these steps:

1. Open your router (typically at http://192.168.1.1 or http://192.168.0.1) and go to NAT/Virtual servers(port forwarding,...)
2. Add port 7371 (for testnet, or 7370 for mainnet and 7372 for regtest) to all port fields (internal, external, TCP, UDP)
3. Set protocol to both TCP/UDP
4. Use your computers IP within your LAN as Server IP address (192.168.1.*)
5. Select the correct interface 
6. Add the following program arguments when you startup the Bitsquare application:

--node.port=7371 --node.useManualPortForwarding=true  (7371 is for testnet)

(Please note: Every router is different. Please consult the manual for your router if these instructions don't match your router interface)

## Port Forwarding Router Interface Examples

Here are two examples of what the settings could look like in your router menu:  

### Example #1

![](http://www.screenshot.at/images/portforwarding_example.png)

### Example #2

![](http://i.imgur.com/Dqm6qQu.png)