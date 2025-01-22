1: 

`# Clears the IPv4 Address from the Ethernet0 Interface'

'(Get-NetIPAddress -AddressFamily IPv4 | Where-Object { $_.InterfaceAlias -ilike "Ethernet0" } ).IPAddress`

2:

