

1, flash the os for example ubuntu, arch or windows
- OS: `lsb_release -a` or `cat /etc/os-release`
- CPU: `lscpu`
- RAM: `free -h`
- Storage: `lsblk` or `df -h`
- GPU: `lspci | grep -i vga`
- nvidia-smi
- 
2 Seup host name  
hostnamectl
hostname -i
3, Establish SSh connection 
sudo systemctl status ssh
4, Install net-tools 
sudo apt install net-tools
sudo apt install wireless-tools
sudo snap install network-manager