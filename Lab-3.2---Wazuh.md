# Lab 3.2 - Wazuh
 In this new lab, we are going to experiment with a far more modern logging system called Wazuh.  Wazuh is one of several ELK based SIEMs. Below is the network visual:

![image](https://github.com/user-attachments/assets/c16d1f25-18f7-445c-9384-2d303994157c)


## Parts
### 1. [**Installation**](https://github.com/lizzy9596/my-tech-journal/wiki/Lab-3.2---Wazuh/_edit#installation) 
### 2. [**Wazuh Agent**](https://github.com/lizzy9596/my-tech-journal/wiki/Lab-3.2---Wazuh/_edit#wazuh-agent-web01)
### 3. [**Notes**](https://github.com/lizzy9596/my-tech-journal/wiki/Lab-3.2---Wazuh#notes)


## Installation
To start I made sure that I took a snapshot of the wazuh server. 

Next I downloaded using wget instead of the single node installation on the lab. I used this command: `wget https://packages.wazuh.com/4.7/wazuh-install.sh && sudo bash ./wazuh-install.sh -a		
sudo bash ./wazuh-install.sh -i -o -a` 
> The install was rather lengthy but successful.

After the installation I recorded my password and navigated to the wazuh server using HTTP://172.16.200.10. I logged in with the credentials providers. Here's the dashboard:


## Wazuh agent web01

## Notes

