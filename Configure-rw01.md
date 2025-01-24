**Make sure the system is on the wan Network**

1. Secure your champuser default account by changing the password (pwd champlain)
* `passwd`

2. Add a new sudo user called yourname
* ` sudo adduser elizabeth.mayo`
* `sudo usermod -aG sudo elizabeth.mayo`

3. Set your hostname
* `sudo hostnamectl set-hostname rwo1-elizabeth.mayo`

4. Check connectivity

![{F6AD6E38-9419-47F1-B24D-8890130EF264}](https://github.com/user-attachments/assets/f86c45a8-0d19-4e43-9c74-89b37a1e44fa)

> If having difficulties connecting to the internet open nmtui and manually configure.
## After configuring everything 
add the following IP route 

![image](https://github.com/user-attachments/assets/4f2e958d-8ed9-4421-be32-e53975ea6d27)

