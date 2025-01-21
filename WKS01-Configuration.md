* Using lusrmgr.msc create a new super admin user ( [Instructions ](https://docs.google.com/document/d/1mnjUIZ1UqK6Klw2ZKlOs8Gf7nMETFqud6lb-eIyD2HE/edit?tab=t.0#heading=h.guaw6r7wcr5j) )
* static IP address is 10.0.5.100, netmask is 255.255.255.0 and gateway and DNS is 10.0.5.2 (the fw01 LAN interface).  
* system hostname of wks01-elizabeth.

Navigate to https://10.0.5.2 and login using admin/pfsense

Follow the FW wizard and make the following changes:
* hostname:fw01-elizabeth
* Domain: elizabeth.local
* Primary DNS Server 8.8.8.8
* Uncheck block RFC1918 Private Networks (Step 4)

