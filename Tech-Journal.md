# Lab 2-1

## Basic Cisco Commands
**enable:** > to #<br />
**# configure terminal (config t):** # to config mode (config)<br />
**(config) interface _[interface]_:** config mode to specific interface or VLAN configuration (config to config-if)<br />
**(config-if) ip address _[ip address] [subnet mask]_:** configures interface address<br />
**(config-if) no shutdown:** enables interface 
**exit:** return to previous configuration level

## Ease-of-Access Commands
**(config) interface range FastEthernet 0/_x-y_:** Configure multiple interfaces (config to config-if-range)<br />
**(config-if-range) switchport access vlan _[vlan number]_:** Defines the VLAN for all interfaces defined in the range from the previous command

## Trunk Ports
On the switch, navigate to the interfaces and change the interface that is being used as a trunk from **Access** to **Trunk**<br />
Make sure both interfaces (ends of connection) are set to **Trunk**

## Routing Commands
**(config) ip routing:** Turns routing on for multilayer switches<br />
**(config) interface vlan _[vlan number]_:** Opens VLAN configuration (config to config-if)<br />
**(config-if) ip address _[ip address] [subnet mask]_:** Set the IP address for the given VLAN

# Lab 3-3

## 