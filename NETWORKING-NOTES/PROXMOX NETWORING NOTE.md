# PROXMOX


sudo nano /etc/network/interfaces
sudo systemctl restart networking
sudo ifdown vmbr0 eth0 && sudo ifup eth0 vmbr0
sudo iptables -t nat -L POSTROUTING -n -v
sudo iptables -t nat -L POSTROUTING -n -v | grep 10.0.1.0

# or for LXC containers:
pct list
qm list
qm config <VMID> VMID IS THE VM ID #
qm start <VMID> --verbose


# Check if ProxmVE services are running

systemctl status pveproxy
systemctl status pvedaemon
systemctl status pve-cluster