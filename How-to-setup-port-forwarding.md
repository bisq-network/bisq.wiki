At the moment the Bitsquare application only supports two modes:
* automatic port forwarding (via UPnP or NAT PMP); or 
* manual port forwarding. 

We plan to add Relay Mode in the future. If automatic port forwarding fails and you have access to your router settings you can easily setup port forwarding manually (or enable UPnP if it was disabled). 

## Enable Port Forwarding Manually

To enable port forwarding manually please follow these steps:

1. Open your router (typically at http://192.168.1.1 or http://192.168.0.1) and go to NAT/Virtual servers(port forwarding,...)
2. Add port 7366 to all port fields (internal, external, TCP, UDP)
3. Set protocol to both TCP/UDP
4. Use your computers IP within your LAN as Server IP address (192.168.1.*)
5. Select the correct interface 
6. Add the following program arguments when you startup the Bitsquare application:

--node.port=7366 --node.useManualPortForwarding=true

If you use gradle to run from the source code start with that:
./gradlew run -Pargs="--node.port=7366 --node.useManualPortForwarding=true"

(Please note: Every router is different. Please consult the manual for your router if these instructions don't match your router interface)

## Port Forwarding Router Interface Examples

Here are two examples of what the settings could look like in your router menu:  

### Example #1

![](http://www.screenshot.at/images/portforwarding_example.png)

### Example #2

![](http://i.imgur.com/Dqm6qQu.png)