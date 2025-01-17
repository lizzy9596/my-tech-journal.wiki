#### Rw01: 
* Add sudo user
* Configure IP configuration (ip, mask, gateway etc.)
* Configure IP route to direct certain traffic to the organization’s DMZ

#### Fw01:
* Add and set adapters in VSphere
* Configure hostname
* Configure ip address configuration per the 3 interfaces
* Set default routing rules
* Set DNS forwarding and forwarding rules
* Set NAT rules

#### Web01:
* Add user, set password, add to sudo (wheel) group
* Set hostname
* Set ip configuration including Gateway and DNS
* Set firewall rules
* Configure as a web server
* Configure as rsyslog client

#### Log01:
* Add user, set password, add to sudo (wheel) group
* Set hostname
* Set ip configuration including Gateway and DNS
* Set firewall rules
* Configure as rsyslog server