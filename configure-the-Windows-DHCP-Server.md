https://4sysops.com/archives/how-to-install-a-dhcp-server-on-server-core/


**Powershell Commands on Windows File Server**
Install-WindowsFeature DHCP -IncludeManagementTools 
> installs the DHCP service on the Windows file server

Add-DhcpServerv4Scope -Name -StartRange -EndRange -SubnetMask 
> creates a DHCP pool

Set-DhcpServerv4OptionValue -DNSServer -DNSDomain -Router 
> adds additional information to the DHCP pool

Add-DhcpServerInDC 
> adds the local server as a DHCP server in the domain

Get-DhcpServerInDC 
> shows all DHCP servers in the domain

Get-DhcpServerv4Lease -IPAddress
> shows the leased IP for the local DHCP server

AD Server Management
> AD Roles and Features

Install DHCP Manager feature
Can now remotely manage FS01 as a DHCP server