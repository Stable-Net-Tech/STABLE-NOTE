### **Network Interface Commands**
These commands are used to view and manage network interfaces.

1. **`ls /sys/class/net`**  
   - Lists all available network interfaces on the system.

2. **`ip addr show`**  
   - Displays IP addresses and details for all network interfaces.

3. **`nmcli device status`**  
   - Shows the status of network devices managed by NetworkManager.

4. **`netstat -i`**  
   - Displays a table of network interfaces and their statistics (e.g., packets sent/received).

5. **`nmcli device show`**  
   - Provides detailed information about network devices managed by NetworkManager.

6. **`ip -br -c link show`**  
   - Displays a brief, colorful summary of network interfaces and their status.

7. **`ip -br -c addr show`**  
   - Shows a brief, colorful summary of IP addresses assigned to interfaces.

8. **`ifconfig`**  
   - Displays or configures network interfaces (deprecated in favor of `ip` but still widely used).

9. **`iwconfig`**  
   - Displays or configures wireless network interfaces.

10. **`arp -e`**  
    - Shows the ARP table (IP to MAC address mappings) in a readable format.

11. **`getmac /v`**  
    - (Windows) Displays the MAC addresses of network interfaces.

---

### **System and OS Information**
These commands provide information about the operating system and network-related configurations.

12. **`os version`**  
   - (Not a standard command) Typically, you can use `cat /etc/os-release` or `hostnamectl` to check the OS version.

13. **`lsb_release -a`**  
   - Displays Linux Standard Base (LSB) and distribution information.

14. **`hostnamectl`**  
   - Shows system hostname and related settings, including OS version.

---

### **Network Configuration and Management**
These commands are used to configure and manage network settings.

15. **`nmcli`**  
   - A command-line tool to control NetworkManager for managing network connections.

16. **`route`**  
   - Displays or modifies the system's routing table.

17. **`ip route show`**  
   - Displays the routing table (modern alternative to `route`).

18. **`iwconfig`**  
   - Configures wireless network interfaces (e.g., SSID, frequency).

---

### **Additional Useful Networking Commands**
Here are some more commands that are useful for networking tasks:

19. **`ping <host>`**  
   - Tests connectivity to a remote host by sending ICMP echo requests.

20. **`traceroute <host>`**  
   - Traces the path packets take to reach a remote host.

21. **`nslookup <domain>`** or **`dig <domain>`**  
   - Queries DNS to resolve a domain name to an IP address.

22. **`ss -tuln`**  
   - Displays listening ports and sockets (modern alternative to `netstat`).

23. **`curl <URL>`**  
   - Transfers data from or to a server (useful for testing web connectivity).

24. **`wget <URL>`**  
   - Downloads files from the web.

25. **`ssh <user@host>`**  
   - Connects to a remote server securely using SSH.

26. **`scp <file> <user@host:path>`**  
   - Securely copies files between local and remote systems.

27. **`iptables -L`**  
   - Displays firewall rules (if using `iptables`).

28. **`nmap <target>`**  
    - Scans a host or network for open ports and services.

29. **`ethtool <interface>`**  
    - Displays or configures network interface settings (e.g., speed, duplex).

30. **`tcpdump -i <interface>`**  
    - Captures and analyzes network traffic on a specific interface.

31. **`mtr <host>`**  
    - Combines `ping` and `traceroute` for continuous network diagnostics.

32. **`whois <domain>`**  
    - Retrieves domain registration information.

33. **`netplan apply`**  
    - Applies network configuration changes (used in systems with Netplan).

---

### **Summary of Commands by Use**
34. **List Interfaces**: `ls /sys/class/net`, `ip addr show`, `ifconfig`, `ip -br -c link show`
35. **Interface Status**: `nmcli device status`, `netstat -i`, `iwconfig`
36. **IP and MAC Addresses**: `ip addr show`, `arp -e`, `getmac /v`
37. **Routing**: `route`, `ip route show`
38. **NetworkManager**: `nmcli`, `nmcli device show`
39. **System Info**: `hostnamectl`, `lsb_release -a`
40. **Diagnostics**: `ping`, `traceroute`, `mtr`, `nmap`, `tcpdump`
41. **DNS**: `nslookup`, `dig`, `whois`
42. **File Transfer**: `curl`, `wget`, `scp`
43. **Firewall**: `iptables -L`


### Basic Commands:

bash

# 1. Check connection status
nmcli connection show
nmcli device status

# 2. Connect to WiFi
nmcli device wifi list                    # List available networks
nmcli device wifi connect "SSID" password "password"

# 3. Create/manage connections
nmcli connection add type ethernet ifname eth0 con-name "MyEthernet"
nmcli connection add type wifi ifname wlan0 ssid "MyWiFi"

# 4. Modify existing connections
nmcli connection modify "MyEthernet" ipv4.addresses "192.168.1.100/24"
nmcli connection modify "MyEthernet" ipv4.gateway "192.168.1.1"
nmcli connection modify "MyEthernet" ipv4.dns "8.8.8.8"

# 5. Bring connections up/down
nmcli connection up "MyEthernet"
nmcli connection down "MyEthernet"

# 6. Delete connections
nmcli connection delete "MyEthernet"
