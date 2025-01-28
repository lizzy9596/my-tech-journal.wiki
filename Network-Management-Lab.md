
***
# Network Management Lab
In this lab, we are going to configure SNMP services on fw01, web01 and ad01.  We are going to configure a network monitoring system called nmon01, where we will query our systems for SNMP properties. (from lab)

Lab parts:

1. [Configure snmp](https://github.com/lizzy9596/my-tech-journal/wiki/Network-Management-Lab/_edit#configure-snmp)
2. [Configure Nmon01](https://github.com/lizzy9596/my-tech-journal/wiki/Network-Management-Lab/_edit#configure-nmon01)
3. [Install snmp Client on nmon01](https://github.com/lizzy9596/my-tech-journal/wiki/Network-Management-Lab#install-and-test-snmp-client-on-nmon01)
4. [Install snmpd on web01](https://github.com/lizzy9596/my-tech-journal/wiki/Network-Management-Lab/_edit#install-snmpd-on-web01)
5. 

## Configure SNMP
To start this lab I had to configure my firewall to allow SNMP. I did this by opening pfsense on the wks01 browser. After this I went to "Services" and then "SNMP". Here I enabled SNMP Daemon and did the below SNMP Daemon Setting. Finally, I set the interface binding to LAN. I saved and restarted after,

![image](https://github.com/user-attachments/assets/a2f1e54a-e3f7-465c-990e-ccbb5de1663b) 

## Configure nmon01
I connected nmon01 to the LAN. Then I ran the nmtui command, to configure the network settings and hostname. (below is network settings)
![image](https://github.com/user-attachments/assets/362f9e09-45a7-4720-acf3-abebaeb96519)

I then changed the root password using `pwwd root`. After I created a new admin account and gave it root privileges. 
![image](https://github.com/user-attachments/assets/5107cc63-3b4d-4d27-bab6-ef51ea4e7464)

After creating the user, I added the PTR and A lookup zone in mgmt01-sys265. To do this I opened the DNS manager for ad01 in server manager and added the below settings. 

![image](https://github.com/user-attachments/assets/dd388fad-0669-44c5-8817-055e7ef11a5a)

After I disabled ssh on nmon01 in the root account using the command: `sudo nano /etc/ssh/sshd_config`. I then scrolled down to the Authentication section and replaced #PermitRootLogin with no. I then restarted ssh. 

## Install and Test SNMP Client on nmon01
After successfully configuring the network and disabling the ssh on the root account, I was able ssh into nmon01 on mgmt.  I ran the command 'sudo yum install net-snmp-utils` to install SNMP Client.
![image](https://github.com/user-attachments/assets/42eaa218-ded7-434e-93ad-c9ecff6b7896)
snmpwalk -Os -c SYS265 -v2c FW01-isaiah system

## Install SNMPD on web01
Following similar steps to the configuration of nmon01 I was able to ssh into web01 and install snmpd
![{47978D79-99A8-4730-ABBF-F5E55FB412CA}](https://github.com/user-attachments/assets/52326201-d211-44da-9863-c9a9c6430ef6)

I was then able to install snmp on web01 using the command `sudo yum install net-snmp-utils net-snmp`.

After the install I needed to back up my configuration. To do this I first went into the snmpd conf directory by running `sudo mv snmpd.conf`
and then ran `sudo mv snmpd.conf snmpd.snmp.conf.backup` to backup the file.

I then ran the command sudo nano snmpd.conf to edit the new configuration file. I added the following code. (I ended up editing in vi)
![{7B0A1E2D-63C6-42C5-8B4C-A1F2DF17A560}](https://github.com/user-attachments/assets/315cbc1d-a1bb-4cd0-8828-3e7b3d51f6e3)


## Install SNMP Service on AD01
## Install SNMP Tools on MGMT01
## Enable Remote Management on AD01
## SNMP Service Security Properties on AD01
## Capturing snmp packets nmon01->web01
