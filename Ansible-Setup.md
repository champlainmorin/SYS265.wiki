https://github.com/champlainmorin/SYS265/tree/main/ansible

Installing ansible was a pain, but most of it was really good stuff. To begin, I set up accounts on each ansible system, named deployer, that had sudo privileges. On Ubuntu it was adding the sudo group, on CentOS it was adding the wheel group. 

I then on the deployer account for the main controller, downloaded and installed ansible with this command: 

`sudo apt install ansible sshpass python3-paramiko`

From there, I made it possible to get root access without prompting for a password for the account deployer on all machines by editing /etc/sudoers.d/sys265 and adding:

`deployer              ALL=(ALL)                  NOPASSWD:ALL`

I then created an RSA public/private key pair with the command `ssh-keygen -b 2048 -t rsa` on the controller, and then I copied the public key over from the controller to the other ansible devices via, `ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@[DNSname]`. I then disabled PasswordAuthentication on the client devices via editing `/etc/ssh/sshd_config` such that the line "PasswordAuthentication yes" was changed to no. I then restarted the ssh service with `sudo systemctl restart ssh`.

The working directory for ansible should be named ansible, with a single subdirectory, named roles. Also within ansible should be an inventory.txt file where each line is either a DNS name or an IP address of the devices that are the ansible clients. 

To install an ansible module, I would start by being in my created ansible directory on the controller. From there, I would run the command:

`ansible-galaxy install [PACKAGENAME] -p roles/`

This installs the package to the roles folder. To make a playbook to then use this module is quite simple, with all that is being necessary is a .yml file with the proper configuration. Here is the example given for the webmin package:

- name: webmin SYS265
  hosts: webmin
  become: true
  vars:
    install_utilities: false
    firewall_enable: true
  roles:
  - semuadmin.webmin

  tasks:
  - name: add firewall rule
    firewalld:
      port: 10000/tcp
      permanent: true
      state: enabled


