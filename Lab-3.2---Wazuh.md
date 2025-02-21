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

![{5A7AE39D-70E1-4BF8-AE2C-8B704FDBEDE0}](https://github.com/user-attachments/assets/b254f08d-9c30-405c-907e-88927554664d)

## Wazuh agent web01
Now that I have the dashboard I was able to start configuring the agents. To start I opened the groups tab in Wazuh found here and created a group called linux:

![{9A886B10-83FB-4360-8444-8C193F962712}](https://github.com/user-attachments/assets/9103dd5d-37c3-4064-bc84-fa0996c6b790)

I then navigated to the agents screen in Wazuh and deploied a new agent with the following configuration:
* Redhat/CentoS
* CentOS 6 or higher (Note, it will work on rocky 8)
* x86_64
* 172.16.200.10
* Linux

I then used the comnmand provided and downloaded the agent on Web01. Command:

![{F04811FC-D6EC-4305-9205-5DA113DB6747}](https://github.com/user-attachments/assets/b44b6c2e-10bc-4942-bf6e-4412468d2c7e)

I then needed to reload the daemons and start the agents:

> sudo systemctl daemon-reload
> 
> sudo systemctl enable wazuh-agent
> 
> sudo systemctl start wazuh-agent

Now I was able to see my web01 on the agents:

![{7B21D367-7E8D-488E-A3A4-1451092F7BF9}](https://github.com/user-attachments/assets/de315c27-0434-4078-a2ee-3ea7397697ba)

Next I needed to create some events to look at wazuhs security events tab, to do this I just tried to ssh into web01 using invalid credentials:

![{290A12B5-37D5-417D-A16C-05C6AF6129F7}](https://github.com/user-attachments/assets/09f25d52-8a64-4921-a0e6-569a4e77fa7b)



## Notes

