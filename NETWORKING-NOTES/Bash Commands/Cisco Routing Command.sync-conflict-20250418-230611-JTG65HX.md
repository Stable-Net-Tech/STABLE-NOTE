**CISCO ROUTER COMMANDS**

sudo screen /dev/ttyUSB0 9600
sudo picocom -b 9600 /dev/ttyUSB1


==always run this **first**== 
version 
show running-config
show ip interface brief
show ip route
copy running-config startup-config
write memory (save it to config file)
reload (reboots the router )

# Allow Router2 and Router3 to forward traffic to Router1 subnet
iptabels -FORWARD -s 192.168.1.254/24 ACCEPT