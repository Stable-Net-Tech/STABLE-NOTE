**CISCO ROUTER COMMANDS**

### Connecting to Physical Cisco Routers and Switches 

sudo screen /dev/ttyUSB0 9600
sudo picocom -b 9600 /dev/ttyUSB1
telnet (ip address)
Ssh (ip address)

Note ( ssh on vty command 
hostname
ip domain -name
crypto key generate rsa
transport input ssh)

Network Configuration Sources

Console port / console terminal
Auxilary Port / console terminal 
Vertval Terminal / VTY / via Telnet 
TFTP / Set up TFTP Server 
Network Management Station 


#### Run this first codes to see you configuration and changes  

version 
show running-config
show ip interface brief
show ip route
copy running-config startup-confignat
show vlan brief
show ip ospf interface (interface type)
show cdp neighbors
show ip config global
show ip nat translation 

##### Run this commands to configure your router and switches 

en (enable)

config t (config terminal)


#### Lab Practice Topics 

Vlans
VTP
STP
CSW2



write memory (save it to config file)
reload (reboots the router )


