## Configuration
Keep on the DMZ network
Using a similar configuration as web01 as followed: 
![{EF270FC4-B902-4DBB-BEBC-AE0E7535AF6F}](https://github.com/user-attachments/assets/0fcfbdb1-c80f-4f58-8142-f9ff69844501)


## Troubleshoot
Configuration and routing were correct but the system was unable to ping Google to resolve. I checked the cat /etc/resolv.conf and got this output. 
![{B93FCFA0-2BDE-4E63-978D-00EFA854012D}](https://github.com/user-attachments/assets/0a16cff8-aa1d-41f5-86d3-c441e5b89ac5)
To resolve I opened in Nano and edited the file.
![{66BA2BD7-E4CB-4617-87ED-7F01E0815197}](https://github.com/user-attachments/assets/712d397e-f5d1-4e0f-b7ec-6cd628695107)

## Configuring rsyslog services on log01


