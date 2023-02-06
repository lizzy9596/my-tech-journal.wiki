## Overview:

In this lab, you will use Packet Tracer to simulate a small network consisting of 4 computers and a switch.  You will examine the address table of the switch and ARP tables of the computers. Then you will initiate some communication between the machines and watch the frames.  Analysis of the frame contents will help understand how ARP and Ethernet work

## Steps:

1. Start Packet Tracer and sign in with your Cisco Academy Credentials
2. Use the Devices Section in the lower left to build a simple network diagram using 4 generic 
   computers and a switch
  * Select the Device Category, locate the device you want, and click-drag into the workspace
  * Do not connect the computers to the switch yet. (will embed graphic)

3. Hold the mouse over each computer to see the configuration. Gather information about the devices and answer the following questions

**SUBMIT:** 
* **What is the MAC address of PC0?** 00E0.F706.9E8A
* **Is there an IP address?** no
> Hold the mouse over the switch to see the configuration.
Are there IP addresses assigned? no

4. Click on PC0 - Desktop Tab
5. Open the Command Prompt 
6. Type arp  –a to  see the arp table and review to see if there are any entries

7. Assign IP addresses to the computers (use 4 addresses on the same network : 10.10.10.X) 
* What does it mean for PCs to be "on the same network"? 
8. Select the computer, then Config tab, then FastEthernet0 ( Fa0)
### Configure the IP addresses as follows.  Use a netmask of 255.255.255.0 
|  PC | Second Header |
| ------------- | ------------- |
| 0  | 10.10.10.100  |
| 1  | 10.10.10.101  |
| 2  | 10.10.10.102  |
| 3  | 10.10.10.103  |

* Review the ARP table entries of the PC's again

9. Examine the address table of the switch.  
10. Click on the switch and the select CLI.   This is the Command Line Interface.   You need to get to the root CLI prompt which looks like Switch
* If the prompt looks like:  Switch>,  then type enable to enter admin mode
* If the prompt looks like  Switch (config)#  type exit to get back to the basic mode for admin
* Then type show mac-address-table
* Review the table format for Mac Address and Port
11. Use Ethernet cables to connect  the computers to the switch.
12. The "Lightening Bolt" in lower left will allow you to add connections between devices
* Use the straight black cable (ethernet straight-through) to connect PC0 to Fa0/10 on the switch, PC1 to Fa0/11...

13. On PC0, open the Desktop and select Command Prompt.
* From the command prompt on PC0, ping PC3 using it’s IP address.

**SUBMIT:** Screenshot showing successful ping between PC0 and PC3
![pingciscocomputer1to3](https://user-images.githubusercontent.com/113960428/217019473-1864df03-c068-4b94-b495-05f13682fcfe.PNG)

* Verify that all of the PC's can ping one another.  If not, troubleshoot and fix!
* Now, inspect the configuration of the Switch using the steps outlined above in step 6 for the CLI and show mac-address-table.
**SUBMIT:** Complete the following table 

| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |

**SUBMIT:** Screenshot of Packet Tracer showing all 4 PC's connected to switch 
![ciscopacketlab4-1](https://user-images.githubusercontent.com/113960428/217020494-1c779d21-5c93-4786-8de2-4f5e67f3d1a5.PNG)
