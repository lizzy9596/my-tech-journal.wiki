### Network Adapter:

![{46C557D6-E8F6-4252-9AFC-65617073449A}](https://github.com/user-attachments/assets/0e94903d-10c3-4615-a054-63bb8bbe3fe3)

### Setting the hostname:
![{D878DDB1-EDB6-4CAA-9C82-B986B23CC735}](https://github.com/user-attachments/assets/f51a9ede-7a86-434d-914d-6ba606051025)
> Continue to exit until you see the hostname.

### Interface assignment:
![{356DB4B6-13EE-42A5-B8F1-4D897494E319}](https://github.com/user-attachments/assets/e20a06bf-62ed-479a-bd77-84657da40857)
![{4764BDCB-39C9-41A6-933B-C422DB5C7D57}](https://github.com/user-attachments/assets/031ae074-f833-4182-832d-0f1fc1f0eee8)

### Gateway and DNS:
![{793DCEE2-11EB-451B-8644-5CCB9D857777}](https://github.com/user-attachments/assets/e5b91893-aa70-47ae-8247-f88b54399992)

### Configure fw01 for NAT and DNS Forwarding:
`configure`

`set nat source rule 10 description "NAT FROM DMZ to WAN"`

`set nat source rule 10 outbound-interface eth0`

`set nat source rule 10 source address 172.16.50.0/29`

`set nat source rule 10 translation address masquerade`

`commit`

`save`

Configuring fw01 for DNS forwarding 
![{C408FBDE-4A89-4D30-BB11-8B23F484A71B}](https://github.com/user-attachments/assets/aa9cad81-a08d-4fe3-a69b-d73448c258c3)

