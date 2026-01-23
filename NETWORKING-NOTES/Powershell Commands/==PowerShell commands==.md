

Here’s a simplified breakdown of your Windows/PowerShell commands, organized by their use, along with additional useful commands for networking and system management:

---

### **Wireless Network Commands**
These commands are used to manage and troubleshoot wireless networks.

1. **`netsh wlan show profile name="Kix & Trix"`**  
   - Displays details about a specific saved Wi-Fi profile.

2. **`netsh wlan show profile name="Kix & Trix" key=clear`**  
   - Shows the Wi-Fi profile details, including the saved password (in clear text).

3. **`netsh wlan show interface`**  
   - Displays information about the wireless interfaces on the system.

4. **`netsh wlan show`**  
   - Provides an overview of wireless settings and configurations.

5. **`netsh wlan show profiles`**  
   - Lists all saved Wi-Fi profiles on the system.

---

### **Network Diagnostics and Troubleshooting**
These commands help diagnose and fix network issues.

6. **`Test-NetConnection google.com`**  
   - Tests connectivity to a remote host (like `ping` but more detailed).

7. **`ipconfig /flushdns`**  
   - Clears the DNS cache to resolve DNS-related issues.

8. **`netsh winsock reset`**  
   - Resets the Winsock catalog to fix network connectivity issues.

9. **`netsh int ip reset all`**  
   - Resets all TCP/IP settings to default.

10. **`netsh winhttp reset proxy`**  
   - Resets the WinHTTP proxy settings to default.

11. **`netsh advfirewall show allprofiles`**  
   - Displays the status of the Windows Firewall for all profiles (Domain, Private, Public).

---

### **Network Adapter and MAC Address Commands**
These commands are used to manage network adapters and retrieve MAC addresses.

12. **`getmac /v`**  
   - Displays the MAC addresses of all network adapters in verbose mode.

13. **`Get-NetAdapter`**  
   - Lists all network adapters and their status (PowerShell command).

---

### **Service Management Commands**
These commands are used to manage system services.

14. **`systemctl start service_name`**  
   - (Linux) Starts a specific service.

15. **`service service_name start`**  
   - (Linux) Alternative command to start a service.

16. **`systemctl stop service_name`**  
   - (Linux) Stops a specific service.

17. **`service service_name stop`**  
   - (Linux) Alternative command to stop a service.

18. **`systemctl restart service_name`**  
   - (Linux) Restarts a specific service.

19. **`service service_name restart`**  
   - (Linux) Alternative command to restart a service.

20. **`systemctl status service_name`**  
   - (Linux) Displays the status of a specific service.

21. **`service service_name status`**  
   - (Linux) Alternative command to check the status of a service.

22. **`systemctl enable service_name`**  
   - (Linux) Enables a service to start on boot.

23. **`chkconfig service_name on`**  
    - (Linux) Enables a service to start on boot (older systems).

24. **`systemctl disable service_name`**  
    - (Linux) Disables a service from starting on boot.

25. **`chkconfig service_name off`**  
    - (Linux) Disables a service from starting on boot (older systems).

---

### **Additional Useful Windows/PowerShell Commands**
Here are some more commands that are useful for networking and system management in Windows:

26. **`ping <host>`**  
   - Tests connectivity to a remote host by sending ICMP echo requests.

27. **`tracert <host>`**  
   - Traces the path packets take to reach a remote host.

28. **`nslookup <domain>`**  
   - Queries DNS to resolve a domain name to an IP address.

29. **`Resolve-DnsName <domain>`**  
   - (PowerShell) Resolves a domain name to an IP address.

30. **`Get-NetIPConfiguration`**  
   - (PowerShell) Displays detailed IP configuration for all network adapters.

31. **`Set-DnsClientServerAddress -InterfaceIndex <index> -ServerAddresses <DNS_IP>`**  
   - (PowerShell) Configures DNS server addresses for a specific network adapter.

32. **`Restart-NetAdapter -Name <adapter_name>`**  
   - (PowerShell) Restarts a specific network adapter.

33. **`Get-NetTCPConnection`**  
   - (PowerShell) Displays active TCP connections.

34. **`Get-NetFirewallProfile`**  
   - (PowerShell) Displays the status of Windows Firewall profiles.

35. **`Set-NetFirewallProfile -Profile <Domain/Public/Private> -Enabled False`**  
    - (PowerShell) Disables the Windows Firewall for a specific profile.

36. **`Get-Service`**  
    - (PowerShell) Lists all services on the system.

37. **`Start-Service -Name <service_name>`**  
    - (PowerShell) Starts a specific service.

38. **`Stop-Service -Name <service_name>`**  
    - (PowerShell) Stops a specific service.

39. **`Restart-Service -Name <service_name>`**  
    - (PowerShell) Restarts a specific service.

40. **`Get-Process`**  
    - (PowerShell) Lists all running processes.

---

### **Summary of Commands by Use**
41. **Wireless Networks**:  
   - `netsh wlan show profile`, `netsh wlan show interface`, `netsh wlan show profiles`

42. **Network Diagnostics**:  
   - `Test-NetConnection`, `ipconfig /flushdns`, `netsh winsock reset`, `netsh int ip reset all`

43. **Network Adapters**:  
   - `getmac /v`, `Get-NetAdapter`, `ipconfig`

44. **Firewall**:  
   - `netsh advfirewall show allprofiles`, `Get-NetFirewallProfile`

45. **Service Management**:  
   - `systemctl`, `service`, `Start-Service`, `Stop-Service`, `Restart-Service`

46. **DNS and Connectivity**:  
   - `nslookup`, `Resolve-DnsName`, `ping`, `tracert`

47. **PowerShell Networking**:  
   - `Get-NetIPConfiguration`, `Set-DnsClientServerAddress`, `Restart-NetAdapter`

Get-NetIPAddress

