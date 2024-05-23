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
![1](https://github.com/Montassir-Ben/enterprisenetwork/assets/110716017/819aa23e-6da4-42b6-8b73-fd088929b319)
### Interfaces Bonding
![1](https://github.com/Montassir-Ben/enterprisenetwork/assets/110716017/817ccde7-5768-41dc-ab07-59cd4c9bc49b)
![2](https://github.com/Montassir-Ben/enterprisenetwork/assets/110716017/07434a82-0494-4320-981f-2b874cfc19de)
![3](https://github.com/Montassir-Ben/enterprisenetwork/assets/110716017/48ed2150-5442-4093-bd2a-582bced2f042)
![4](https://github.com/Montassir-Ben/enterprisenetwork/assets/110716017/c51ae37e-8a32-4cb5-8505-fdd704d73f17)
![5](https://github.com/Montassir-Ben/enterprisenetwork/assets/110716017/9938e0e5-c706-42de-96ad-b9994ad9cdf3)
![67](https://github.com/Montassir-Ben/enterprisenetwork/assets/110716017/69b93c97-d901-4bcf-afd6-dae46701850b)

### Installing Active Directory

1. In server management click add roles and features
![1](https://github.com/Montassir-Ben/enterprisenetwork/assets/110716017/38d14ef5-2628-4e6a-9d78-0dfa7ff69b26)

2. Next
![2](https://github.com/Montassir-Ben/enterprisenetwork/assets/110716017/e3765150-5bbb-4c52-8402-e88a285ed214)

3. Next
![3](https://github.com/Montassir-Ben/enterprisenetwork/assets/110716017/ba6c6922-7ae5-4c9a-a86a-ae29a4f510e2)

4. Next
![4](https://github.com/Montassir-Ben/enterprisenetwork/assets/110716017/6d71a5c6-2262-458a-930c-b444ddc46dcc)

5. In Roles select Active Directory Domain Services, Add Features and Next
![5  In Roles select Active Directory Domain Services, Add Features and Next](https://github.com/Montassir-Ben/enterprisenetwork/assets/110716017/d09e2730-7c20-488a-a79b-86d3c78ade00)

6. Next
![6](https://github.com/Montassir-Ben/enterprisenetwork/assets/110716017/e26e1200-788a-4482-9e14-d56b977801fe)

7. Next
![7](https://github.com/Montassir-Ben/enterprisenetwork/assets/110716017/a9c72991-5655-4800-8e1b-f4216352c1c7)

8. Install
![8](https://github.com/Montassir-Ben/enterprisenetwork/assets/110716017/7320bda8-890c-4d4d-95b0-60baf7fb9277)

9. Installation completed, now we can promote our server to a domain controller!
![9](https://github.com/Montassir-Ben/enterprisenetwork/assets/110716017/342c4321-ef49-4b5c-9fa6-3e119b533257)

### Active Directory Deployment

1. Promote this server to a Domain Controller
![10  Promote this server to a Domain Controller](https://github.com/Montassir-Ben/enterprisenetwork/assets/110716017/c8d8966b-38f5-426d-88d1-d70e5cd4521f)

2. As we have no forest, we create a new forest with the name of the domain 'company.local'
![11  Deployment Configuration](https://github.com/Montassir-Ben/enterprisenetwork/assets/110716017/15215b74-283e-465b-aa07-959445e56a9f)

3. Enter a restore password (in this project we stick with the generic password 'P@ssw0rd')
![12](https://github.com/Montassir-Ben/enterprisenetwork/assets/110716017/8c345663-3346-40e5-ae03-c8c092a1c8ea)

4. Next
![13](https://github.com/Montassir-Ben/enterprisenetwork/assets/110716017/e87e5045-5754-4893-8c7a-d5acf66ab089)

5. Next
![14](https://github.com/Montassir-Ben/enterprisenetwork/assets/110716017/397d3927-6034-4f21-b12d-483e58e8d0f9)

6. Next
![15](https://github.com/Montassir-Ben/enterprisenetwork/assets/110716017/6a1914fa-713e-4a78-8d56-9814c4dc0c24)

7. Next
![16](https://github.com/Montassir-Ben/enterprisenetwork/assets/110716017/51139e80-ef2d-4db1-9e7a-4a353e649558)

8. Install
![17](https://github.com/Montassir-Ben/enterprisenetwork/assets/110716017/0eece9f6-6164-4b94-b31d-5375b78952eb)

9. A restart is needed
![18  A restart is needed](https://github.com/Montassir-Ben/enterprisenetwork/assets/110716017/80479a7d-e716-4f38-8f07-be891d79ee03)

10. It's working!
![19](https://github.com/Montassir-Ben/enterprisenetwork/assets/110716017/d64f6286-630b-47a0-a52a-b6e2d5c76391)

11. In the start panel you can see Active Directory options are added
![20](https://github.com/Montassir-Ben/enterprisenetwork/assets/110716017/c66b1a26-5239-470b-b0a4-702cf449ce00)

### DNS
### DHCP
### DHCP Test
### Radius
