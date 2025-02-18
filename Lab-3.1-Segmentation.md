## Sementation

## Parts
1. [Configure WKS01](https://github.com/lizzy9596/my-tech-journal/wiki/Lab-3.1-Segmentation#configure-wks01)
2. [Update Firewall](https://github.com/lizzy9596/my-tech-journal/wiki/Lab-3.1-Segmentation#update-firewall)

## Overview
In this lab i worked on segmenting my network and adding a new firewall. Below is a diagram from the lab. 

![{32AE7704-65A8-425F-B273-5D0A953BC1EB}](https://github.com/user-attachments/assets/91bc2272-2656-4552-95e8-a3d6050db00c)

## Configure WKS01
To start I connected wks01 to the LAN. I then changed the hostname in properties to to wks01-elizabeth. Next, I adjusted the network settings to the below: 

> IP Address:  172.16.150.50
> 
> Netmask:  255.255.255.0
> 
> Gateway:  172.16.150.2
> 
> DNS:  172.16.150.2

Finally I created a new named user in my local admin account by using lusrmgr.

## Update Firewall 
Now I needed to create a NAT rule on fw01  between MGMT and the WAN Network. To do this I ran:
![{B7A4C3FA-ECC8-4726-B976-1DB3AAA9A0F7}](https://github.com/user-attachments/assets/9ad2195b-68b6-40ab-b1c8-ee4c8a452444) 
> I added save at the end

## Configure fw-mgmt


