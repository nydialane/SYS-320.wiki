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


### 6:


### 7:

# Part 2 - Directory Listings
