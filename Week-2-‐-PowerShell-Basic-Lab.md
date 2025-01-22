# Part 1 - Networking 

### 1: 

Clears the IPv4 Address from the Ethernet0 Interface

`(Get-NetIPAddress -AddressFamily IPv4 | Where-Object { $_.InterfaceAlias -ilike "Ethernet0" } ).IPAddress`

### 2:

Get the IPv4 PrefixLength from Ethernet0 Interface

`(Get-NetIPAddress -AddressFamily IPv4 | Where-Object { $_.InterfaceAlias -ilike "Ethernet0" } ).PrefixLength`

### 3:

Shows what classes there are of Win32 library that start with "net"

`Get-WmiObject -List | Where-Object { $_.Name -ilike "Win32_Net*" }`

### 4:

Shows what classes there are of Win32 library that start with "net" sorted alphabetically

`Get-WmiObject -List | Where-Object { $_.Name -ilike "Win32_Net*" } | Sort-Object`

### 5:

Gets DHCP Server IP

`Get-CimInstance Win32_NetworkAdapterConfiguration | Where-Object {$_.DHCPEnable -eq $true} | Select-Object DHCPServer`

### 6:

Hide the table headers

`Get-CimInstance Win32_NetworkAdapterConfiguration | Where-Object {$_.DHCPEnable -eq $true} | Select-Object -ExpandProperty DHCPServer`

### 7:

Gets the DNS Server IPs for Ethernet interface and one displays the first one

`(Get-DnsClientServerAddress -AddressFamily IPv4 | Where-Object {$_.INterfaceAlias -ilike "Ethernet*"}).ServerAddresses[0]`

# Part 2 - Directory Listings

### 8:

List all the files in the working directory (.ps1) 

![image](https://github.com/user-attachments/assets/2a6d3ea7-7e7d-4417-92df-ccf61fc3cc18)

Set the execution policy 

`Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope LocalMachine`

### 9:

Creates a folder called "outfolder" if it doesn't already exist

![image](https://github.com/user-attachments/assets/27456bcf-302a-4783-89d4-58b2c9fabf03)


### 10:


### 11:

