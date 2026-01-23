
# ==**NETWORK COMMANDS**==

==network interface command's== 
sudo chattr +i /etc/resolv.conf [ makes resolve confing not reset]
ls /sys/class/net ()
ip addr show
nmcli device status
netstat -i
os version
lsb_release -a
nmcli device show
ip -br -c link show
ip -br -c addr showL
hostnamectl 
lsb_release -a
ifconfig 
arp -e
nmcli
 getmac /v
route
iwconfig

==reset ssh keygeb==
==sudo systemctl restart systemd-networkd (ubuntu)==
==ssh-keygen -R 194.163.165.110==
==ifconfig eth0 down && ifconfig eth0 up==

*==changing you mac addressed in Linux*==

ifconfig ethio 192.168.1.10 netmask 255.255.255.0 broadcast 192168.1.255 ( you can mamunally change you ip address)

nmcli device wifi show-password


ifconfig eth0 hw ether 00:15:4f:31:c2:0c
ip addr add default via 194.163.165.110 dev eth0
sudo ifconfig eth0 down up
sudo ifconfig eth0 down
sudo ip link set eth0 up
sudo ip link set eth0 down
sudo ufw allow 22/tcp
sudo ufw status
sudo ufw reload
sudo ufw enable / disable
ss -tulpn | grep sshd
sudo iptables -L DOCKER
sudo ss -tulpn | grep :22
sudo ss -tulpn | grep ssh
sudo iptables -L INPUT -n -v | grep 22
ip route | grep default
docker network ls
cat /etc/hosts.deny
sudo cat /etc/NetworkManager/system-connections/"Kix & Trix"


cat /proc/sys/net/ipv4/ip_forward
sudo iptables -t nat -L -n -v












ifhwe-support-status --verbose
GET-CimInstance -query "SELECT * from Win32_DiskDrive"