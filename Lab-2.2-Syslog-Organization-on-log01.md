# Syslog Organization on log01
In this lab, I learned how to do logging.

## Parts:
1. [**Set up mgmt01**](https://github.com/lizzy9596/my-tech-journal/wiki/Lab-2.2-Syslog-Organization-on-log01#set-up-mgmt01)
 
     A. [**Set  up NAT and DNS forwarding**](https://github.com/lizzy9596/my-tech-journal/wiki/Lab-2.2-Syslog-Organization-on-log01/_edit#set-up-nat-and-dns-forwarding-to-lan)
    
    B. [**Remote Desktop install**](https://github.com/lizzy9596/my-tech-journal/wiki/Lab-2.2-Syslog-Organization-on-log01/_edit#remote-desktop-install)

2. [**log01 log management**](https://github.com/lizzy9596/my-tech-journal/wiki/Lab-2.2-Syslog-Organization-on-log01/_edit#log01-log-organization-on-log01)

3. [**web01 logging**](https://github.com/lizzy9596/my-tech-journal/wiki/Lab-2.2-Syslog-Organization-on-log01/_edit#web01-logging-authorization-events)

4. [fw01-logging](https://github.com/lizzy9596/my-tech-journal/wiki/Lab-2.2-Syslog-Organization-on-log01/_edit#fw01-logging-authorization-events)

## Set up mgmt01
To start I made sure mgmt01 was connected to the LAN network, I then opened the GUI and configured the system as followed. 

![{074EFC1B-CE38-4B9E-9E8B-702D43BAD00D}](https://github.com/user-attachments/assets/ee2e6463-3cb2-403a-98e2-0310c48f9ef4)
![{30C59289-9779-4A05-BBAB-DC52B9EBCCA3}](https://github.com/user-attachments/assets/4416b8cd-b6be-432a-8ec4-e79c8b7928c0)

I then ran the command `sudo -i` to run commands in root. I then changed the password of root using `passwd` and created a new user: 

![{96B42908-EAFE-4587-B60D-4B8D76833AC8}](https://github.com/user-attachments/assets/3dc92ded-13f0-4299-a61b-3bf452217d74)

### Set up NAT and DNS forwarding to LAN
I need to change the firewalls to get mgmt01 to connect to the internet. To start I opened fw01 and entered the configuration mode.

To create a NAT rule for LAN to WAN I ran the below:

![{C5713A55-FE6F-4017-8F8A-BB7EF9D08A98}](https://github.com/user-attachments/assets/9a3cb0ac-355b-46c3-bccb-841b48f19b00)
![{9629DDC6-4451-44EE-8DA2-4A7D316BCD30}](https://github.com/user-attachments/assets/91ca5212-b8fe-404a-84fd-d544e0715d2e)

Next, I configured the DNS forwarding to the DMZ network:

![{866050B8-549D-41E4-AA6C-DE29800C0C90}](https://github.com/user-attachments/assets/1a4f84c3-2e5c-403b-a553-29fb97268159)

After I was able to ping google!

![{E8D2B69B-3932-441C-B0FC-C70129ED9387}](https://github.com/user-attachments/assets/a3dcd446-ed2e-450d-92f4-f567737a864f)

### Remote Desktop install
Following the tutorial in the lab I was then able to set up a remote desktop on the system. I first logged into chrome under my email. After logging in I navigated to remotedesktop.google.com. Here I went to _set up via SSH_ and downloaded the Debian distribution. I then navigated to the download folder `cd /home/elizabeth/Downloads`. I then ran the command `sudo apt install ./chrome-remote-desktop_current_amd64.deb`. to download the remote desktop. 

While trying to download I ran into a few errors, while trying to run the configuration command I got this error. 

![{D353EAD9-3415-499F-8B1B-4471D9179504}](https://github.com/user-attachments/assets/078465a7-7591-4192-a792-fc1eb780d73b)

## log01: Log Organization on log01
Now I went into log01 and went into my rsyslog.conf file, by running the command `sudo vi /etc/rsyslog.conf`. I commented out the lines from last lab.
 
![{2DBDBDAF-658E-472B-84BB-B17631A6D406}](https://github.com/user-attachments/assets/0faba070-246c-409a-9d8b-364511a51bf1)

For the next part of the configuration I sshed into log01 from mgmt01 using `ssh 172.16.50.5`. After saving I created a new configuration file using `sudo vi /etc/rsylog.d/03-sec350.conf` and filling it with the contents from this [repository](
https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf)
(linked in lab). After configuring I restarted rsyslog. 

![{22A088FD-4931-485A-9598-0232846831D5}](https://github.com/user-attachments/assets/cc4852b0-f11c-47dd-ba5e-c501db7a29bb)

I then went into web01 and ran the command `logger -t SEC350 Testing web01->log01 custom rsyslog configuration` to send a log. 

Next I ran the following commands on mgmt01 to see the logs created:

![{75866C08-0DEC-4C03-B69E-20DA227005E6}](https://github.com/user-attachments/assets/67e67970-640e-405f-866e-cd0d298f8d23)
![{D72B86F5-F50B-43B8-BFA7-AA010E46FBD1}](https://github.com/user-attachments/assets/f514d6d6-d0fa-4ab0-a611-b7431fb194c2)

## web01: Logging Authorization Events

On web01 I modified the rsyslog client configuration so events are forwarded to my log server. To start I ran the command `sudo nano /etc/rsyslog.d/sec350-client.conf`. I then added the following: 

![{18647EB8-A981-4713-9DAA-68DABCE35A17}](https://github.com/user-attachments/assets/a4bd69eb-45ea-4197-811e-919851501592)

I then restarted rsyslog and ssh into web01 from rw01. Making sure to have a few failed attempts to get logs. After generating logs I ssh into log01 from mgmt01 to view the logs generated. I then ran this command to see the logs. `cat /var/log/remote-syslog/web01-elizabeth/`.

I had some issues generating logs I only got the following: 
![{E743BBF1-C727-485A-B3F1-2720C52888DE}](https://github.com/user-attachments/assets/74a16373-f86c-486f-8a0b-bcb5ef9e4a02)

After some troubleshooting I realized it was a typo in my configuration file, I'm now able to view the log messages. 
![{27C18A7D-E78F-457D-B03A-07E8B4269FED}](https://github.com/user-attachments/assets/1c2df425-e476-4c01-bca5-e8fd4b8a1f06)

## fw01: Logging Authorization Events
To start I ssh into the firewall from mgmt01. After I went into the yvos configuration to send authentication messages from fw01 to log01. Using the below commands. 
![{D2C7FFF9-802A-4CE5-9E83-99C05851E149}](https://github.com/user-attachments/assets/ff6e3c2f-9e10-4600-823c-f0398646a5a1)

Next I needed to generate some failed login attempts. I simply repeated used the wrong credentials to try and ssh into the firewall

### Install Tree on log01
To view the logs I needed to first install tree on log01. To do this I had to first configure the base settings following this [guide](https://www.tecmint.com/fix-cannot-find-a-valid-baseurl-for-repo/). I went into the file using `/etc/yum.repos.d/CentOS-Base.repo`. I uncommented the base URL lines and changed mirror to vault. The file is now as shown: 
![{607C8EEC-61A7-4354-B4AA-2ED02A22DE4E}](https://github.com/user-attachments/assets/e32cfce7-f458-4179-9efc-db5568d8acb8)

I was then able to run `sudo yum install tree`
After installation I was able to see the logs:

![{A117FC06-7A27-47DC-9158-E806A0257163}](https://github.com/user-attachments/assets/39598dc2-af90-44d6-b318-57c43e18d0a5)



