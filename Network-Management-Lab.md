
***
# Network Management Lab
In this lab, we are going to configure SNMP services on fw01, web01 and ad01.  We are going to configure a network monitoring system called nmon01, where we will query our systems for SNMP properties. (from lab)

# Table of Contents
### Configure fw01's SNMP Service
### Configure nmon01
### Install and Test SNMP Client on nmon01
### Install SNMPD on web01
### Install SNMP Service on AD01
### Install SNMP Tools on MGMT01
### Enable Remote Management on AD01
### SNMP Service Security Properties on AD01
### Capturing snmp packets nmon01->web01

## Configure fw01's SNMP Service
To start this lab I had to configure my firewall to allow SNMP. I did this by opening pfsense on the wks01 browser. After this I went to "Services" and then "SNMP". Here I enabled SNMP Daemon and did the below SNMP Daemon Setting. Finally, I set the interface binding to LAN. I saved and restarted after,

![image](https://github.com/user-attachments/assets/a2f1e54a-e3f7-465c-990e-ccbb5de1663b) 

## Configure nmon01


## Install and Test SNMP Client on nmon01
## Install SNMPD on web01
## Install SNMP Service on AD01
## Install SNMP Tools on MGMT01
## Enable Remote Management on AD01
## SNMP Service Security Properties on AD01
## Capturing snmp packets nmon01->web01
