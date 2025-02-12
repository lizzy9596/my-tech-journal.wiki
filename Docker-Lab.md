## Docker Lab
The goal of this lab is to configure docker01 and gain experience using docker. 

## Parts:
1. [**Configuration**](https://github.com/lizzy9596/my-tech-journal/wiki/Docker-Lab#configuration)

## Configuration:
To start I connected the system to the LAN.

After getting the system booted, I ran the command `sudo nano /etc/netplan/00-installer-config.yaml` . I then edited the file as followed:

![{47175E51-8A3A-4602-810E-4180BCB7A4F3}](https://github.com/user-attachments/assets/0739155a-196f-4344-a2b0-926d531dd89a)

After I updated with the command `sudo netplan apply`, I did get a error about inconsistent indentation and had to update the file. 

Next I needed to configure the hostname, to do this I ran the command `sudo nano /etc/hostname`. I changed it from ubuntu to Docker01-elizabeth. I confirmed by running `hostnamectl`.

![{5C8314D8-63FA-41DE-AA20-2E4D188193B5}](https://github.com/user-attachments/assets/6f6bedbb-7584-4427-a3e4-12bc7e7a2e9f)

After configuring hostname I needed to create a name user. To start I did `sudo adduser elizabeth-adm`. I then needed to add the user to the sudo user group, I used `sudo usermod -aG sudo elizabeth-adm`

I then ran the command sudo nano /etc/cloud/cloud.cfg and changed the preserve_hostname setting to true.

![{AA506B49-B532-4A0B-801B-4463267BEC76}](https://github.com/user-attachments/assets/44ecd837-abb5-4b21-b78d-b8537df37136)

I then needed to configure the ssh file. I opened the file with  `sudo nano /etc/ssh/sshd_config`. I then uncommented and add no to the _PermitRootLogin_.

