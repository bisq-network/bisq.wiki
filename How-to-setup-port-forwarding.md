At the moment the Bitsquare application only supports automatic port forwarding (via UPnP or NAT PMP) or manual port forwarding. Later we will add also Relay mode.
If the automatic port forwarding fails and you have access to your router you can easily setup it manually. 

Please follow these steps:

1. Open your router (typically at http://192.168.1.1/ or http://192.168.0.1) and go to NAT/Virtual servers(port forwarding,...)
2. Add port 7366 to all port fields (internal, external, TCP, UDP)
3. Set protocol to both TCP/UDP
4. Use your IP inside your LAN for the Server IP address (192.168.1.*)
5. Select the correct interface 
6. Add those program arguments when you startup the Bitsquare application:
--node.port=7366 --node.useManualPortForwarding=true


Here is a screenshot how it look at my router:  

![](http://www.screenshot.at/images/portforwarding_example.png)