# Basic Cisco Commands
**enable:** > to #<br />
**# configure terminal (config t):** # to config mode (config)<br />
**(config)# hostname _[hostname]_:** set the device hostname<br />
**(config)# interface _[interface]_:** config mode to specific interface or VLAN configuration (config to config-if)<br />
**(config-if)# ip address _[IP address] [subnet mask]_:** configures interface address<br />
**(config-if)# no shutdown:** enables interface<br />
**# exit:** return to previous configuration level

# Lab 2-1

## Ease-of-Access Commands
**(config)# interface range FastEthernet 0/_x-y_:** Configure multiple interfaces (config to config-if-range)<br />
**(config-if-range)# switchport access vlan _[VLAN number]_:** Defines the VLAN for all interfaces defined in the range from the previous command

## Trunk Ports
On the switch, navigate to the interfaces and change the interface that is being used as a trunk from **Access** to **Trunk**<br />
Make sure both interfaces (ends of connection) are set to **Trunk**

## VLAN Commands
**(config)# ip routing:** Turns routing on for multilayer switches<br />
**(config)# interface vlan _[VLAN number]_:** Opens VLAN configuration (config to config-if)<br />
**(config-if)# ip address _[IP address] [subnet mask]_:** Set the IP address for the given VLAN<br />

# Lab 3-3

## Pool Creation
Navigate to the **Services** tab on the server that will be used for DHCP<br />
Click on **DHCP** and turn it on<br />
Name the pool, set the Default Gateway, Start IP, Subnet, and Max Users<br />
(Leave DNS Server, TFTP Server, and WLC Address as 0.0.0.0)<br />
Add the pool

## DHCP Relay
In the interface for each VLAN, use the **ip helper-address** command:<br />
**(config-if)# ip helper-address _[DHCP address]_**

# Lab 4-1

## Creating Subnet Table
Include the following for each subnet in the table before building the network:
* Network Address
* Subnet Mask
* VLAN ID
* Host Ranges
* Default Gateway
* DHCP Pool Range

## DNS Implementation
Assign IP address to the server being used for DNS<br />
Navigate to **Services**, click **DNS**, and turn the service on<br />
Add necessary A records (i.e. _ns.station-ten.com_ or _dhcp.station-ten.com_)<br />
Update DHCP pools with the new DNS address to assign the DNS server to clients

# Lab 5-1

## Static Route
**(config)# ip route _[prefix IP address] [prefix subnet mask] [next-hop address]_**

## Static NAT
**(config)# interface _["inside" network interface]_**
**(config-if)# ip nat inside**<br />
**(config-if)# exit**<br />
**(config)# interface _["outside" network interface]_**<br />
**(config-if)# ip nat outside**<br />
**(config-if)# exit**<br />
**(config)# ip nat inside source static _["inside" device address] [NAT address]_**<br />
(i.e. **(config)# ip nat inside source static 10.0.0.2 50.0.0.1**)

# Lab 5-2

## PAT Configuration
**(config)# ip nat pool _[pool name] [start IP address] [end IP address]_ netmask _[subnet mask]_:** Creates the address pool<br />
**(config)# access-list 1 permit _[internal IP address] [wildcard mask]_:** Defines which internal IPs can use the pool<br />
**(config)# ip nat inside source list 1 pool _[pool name]_ overload:** Assigns pool and access rule to interface with NAT statement, which allows all addresses in the access list to be translated when traveling from the "inside" to the "outside"<br />
**# show ip nat translations:** Verify PAT is working as intended

# Lab 7-1

## OSPF Configuration
**(config-if)# router ospf _[instance number]_:** Creates the OSPF instance (config-if to config-router)<br />
**(config-router)# network _[network address] [wildcard mask]_ area 0:** OSPF advertises on Area 0 to all directly connected networks<br />
Repeat steps on each router interface