## How to disable ssh?

1. First I typed in the command: vi /etc/ssh/sshd_config

2. After I scrolled down to the line PermitRootLogin and changed yes to no!

![image](https://github.com/lizzy9596/my-tech-journal/assets/113960428/f2878f6a-5946-4ca2-a6c4-638deecdd194)

3. After I saved and exited vim.
4. then did command sudo systemctl restart sshd
