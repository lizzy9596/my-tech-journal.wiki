### [[ Fw01 Configuration ]]
Configure the firewall using the prompts
* Don't select VLANs
* em0 is WAN and em1 is LAN 
* WAN interface is set to my assigned IP (10.0.17.110), the LAN IP is set to 10.0.5.2/24
* WAN upstream gateway address is 10.0.17.2
> don't use IPv6 on WAN nor LAN

> don't use firewall for DHCP on the LAN

### WKS01 Configuration
* Using lusrmgr.msc create a new super admin user ( [Instructions ](https://docs.google.com/document/d/1mnjUIZ1UqK6Klw2ZKlOs8Gf7nMETFqud6lb-eIyD2HE/edit?tab=t.0#heading=h.guaw6r7wcr5j) )
* static IP address is 10.0.5.100, netmask is 255.255.255.0 and gateway and DNS is 10.0.5.2 (the fw01 LAN interface).  
* system hostname of wks01-elizabeth.


### AD01 Configuration
* Make sure it is connected to the internet
* use sconfig and configure

#### Configuration of AD01 Server
* On AD01 invoke Powershell and use the CLI to install AD (below)
![{252864C3-3386-4D48-AD17-21BBE33CBB01}](https://github.com/user-attachments/assets/1185390f-19ab-4f57-a7c7-1d8fb5012bd6)
* Then install the forest(below)

![{09D5B7D4-C833-408C-867C-D3B61AAA87B0}](https://github.com/user-attachments/assets/3b074acd-eb3c-4b50-b86e-0cf56bcb0a8b)

### Configure MGMT01
MGMT01 is a Server 2019 with GUI. (taken from lab)
* use sconfig to make updates manual
* Configuration for server management
> *add ad01 to the list of managed servers

![{099C7F24-35FE-411B-A215-78CB2BA45213}](https://github.com/user-attachments/assets/2a8756e2-1a13-4665-b544-62a0c6893ec6)

After adding the roles and features, add user accounts in Active directory:
* first.lastname (domain named user)
* first.lastname-adm (domain named admin)

Next add the DNS records:
* Create a Reverse Lookup Zone for the 10.0.5 network
* Create an A record and PTR record for fw01-yourname


### Troubleshooting
After receiving this error

![dsa msc-error (1)](https://github.com/user-attachments/assets/650dc527-badd-4309-ad24-f599314ebb07)
=

I was able to solve the issue by changing the domain of the system in the system properties setting and restarting the vm. 

### [[ Lecture Notes ]]
