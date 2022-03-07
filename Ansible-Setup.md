https://github.com/champlainmorin/SYS265/tree/main/ansible

Installing ansible was a pain, but most of it was really good stuff. To begin, I set up accounts on each ansible system, named deployer, that had sudo privileges. On Ubuntu it was adding the sudo group, on CentOS it was adding the wheel group. 

I then on the deployer account for the main controller, downloaded and installed ansible with this command: 

`sudo apt install ansible sshpass python3-paramiko`

From there, I made it possible to get root access without prompting for a password for the account deployer on all machines by editing /etc/sudoers.d/sys265 and adding:

`deployer              ALL=(ALL)                  NOPASSWD:ALL`

I then created an RSA public/private key pair with the command `ssh-keygen -b 2048 -t rsa` on the controller, and then I copied the public key over from the controller to the other ansible devices via, `ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@[DNSname]`. I then disabled PasswordAuthentication on the client devices via editing `/etc/ssh/sshd_config` such that the line "PasswordAuthentication yes" was changed to no. I then restarted the ssh service with `sudo systemctl restart ssh`.
