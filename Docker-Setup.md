# Setting Up Docker on Ubuntu 
1) sudo apt update # This is to update the packages installed.
2) sudo apt install apt-transport-https ca-certificates curl software-properties-common # These are prerequisites for docker.
3) curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add - # This adds the GPG key.
4) sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable" # This is adding the repo for docker.
5) apt-cache policy docker-ce # Installing from Docker repo and not Ubuntu's repo.
6) sudo apt install docker-ce # This installs docker.
# Installing docker-compose
1) sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose # This command gets docker-compose.
2) sudo chmod +x /usr/local/bin/docker-compose # This command makes the docker-compose executable.
# For installing Wordpress on Docker AND writing yml file
1) Ensure no tabs and only single spaces for each indentation, and start with the version at the top
2) Follow up with the services, and go from there.
Here is an example of what a YML can look like:
<img width="368" alt="Capture" src="https://user-images.githubusercontent.com/71420491/153810655-804c58fb-342f-49d8-98d1-3d6bc3b56255.PNG">

The image is from https://docs.docker.com/samples/wordpress/ and is used for education purposes. 

# Using Docker
The run command is your best friend, and is how you actually start a container. This is how you use it: "docker run [FLAGS] [CONTAINER IMAGE] [PATH TO COMMAND FOR CONTAINER] [COMMAND FLAGS]". 
If you want to run it detached, you can use the -d flag for run, and if you want to run it with port mapping to host interfaces, you can use the -P flag.

# Setting Up Ubuntu over CentOS
I started by installing the same utility as CentOS, that being Network-Manager. I ran the command "sudo apt install network-manager". From there I simply edited the settings of the network through the "nmtui" command, just like on CentOS.

Adding a sudo user on Ubuntu is just like on CentOS, but instead of the wheel group, there is the adm and sudo groups that I added my user to. I did this with the "usermod -a -G [GROUPNAME] [USERNAME]" command. 