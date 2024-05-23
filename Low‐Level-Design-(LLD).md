# GNS3 preparation

## Internet setup
To connect the topology to internet we can use Nat or Cloud nodes in GNS3, to use cloud you need to add a new NIC in GNS3 VM.
The difference between Cloud and Nat : Nat node will provide you with a one way connection not like the cloud node that enables you to connect the topology to physical devices.

## setup cloud
Turn off windows firewall, Add new NIC to gns3vm and connect the topology to the cloud node to the new interface that you added.

# Campus network

Dhcp ip helper
Using the ip helper-address command sets up a DHCP relay. DHCP only works on the LAN to which it is connected because it uses broadcast, which cannot cross a router. To remedy that situation, DHCP relay was created. It gives DHCP an option so that a router intercepts the DHCP client's broadcast request, creates a unicast request to the DHCP server on a different LAN, and the DHCP server can give a unicast response to the router based on the DHCP option, that then passes on the DHCP response to the requesting DHCP client.


Using a vrrp master for each vlan helps load balancing traffic.
Vrrp can’t load balance between devices in single vlan


4. IP plan
10.0.0.0 /24 p2p connections
10.1.1.0 /24 management 


5. Management vlan
We are dedicating a new vlan for management, because its recommended to not use vlan1 or data vlans for management.

Switch# configure terminal
Switch(config)# vlan 100
Switch(config-vlan)# name Management
Switch(config-vlan)# exit
Switch(config)# interface vlan 100
Switch(config-if)# ip address 10.1.1.9 255.255.255.252
Switch(config-if)# no shutdown
Switch(config-if)# exit
Switch(config)# ip default-gateway 10.1.1.10
Switch(config)# ip name-server 172.16.50.1
Switch(config)# end
Switch# copy running-config startup-config

Do allowed vlan in all trunk interfaces

6. Ospf default route
# Configure the default static route
ip route 0.0.0.0 0.0.0.0 <next-hop IP address>

Configure OSPF to advertise the default route
router ospf <process-id>
default-information originate

# Data center

In the data center we have a server that provides administration services that are DNS, DHCP, Active directory and Radius.

* DNS
* DHCP
* Active Directory
* Radius

## Data center server configuration

### Computer Name
![1](https://github.com/Montassir-Ben/enterprisenetwork/assets/110716017/e6f213ee-5ea5-4a76-8dc6-9aee217ab81b)
### Interfaces Bonding
### AD
### DNS
### DHCP
### DHCP Test
### Radius
