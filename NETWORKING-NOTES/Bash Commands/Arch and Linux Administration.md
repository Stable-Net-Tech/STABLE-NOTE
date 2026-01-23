
# **Arch and Linux Administration**
#  Linux Administration

hostnamectl
cat /etc/*release
uname -a
dmesg | head
uptime
sudo ufw reload
sudo systemctl restart NetworkManager (arch)
sudo systemctl restart vmware-networks vmware-usbarbitrator

curl -I google.com

calibre

calibre-server --port 8080 --listen-on 0.0.0.0 Biography/
sudo ss -tulnp | grep :8080
sudo lsof -i :8080
sudo kill 289