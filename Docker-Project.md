# Setting up the docker-compose.yml File and Folder
To begin, I created a new folder named dockbase, and then followed the default set up for the .yml file for NextCloud. This was done by copying the .yml file on the NextCloud website to my local machine, and then editing it as necessary. For instance, I had to add "--innodb-read-only-compressed=OFF" to the command line in the db section of the compose file, along with a password for mySQL. 

Here is the link to the docker-compose.yml file I made: [https://drive.google.com/file/d/1ICpjzepR5jzVw1CFAWq3Rqb6rhF64S5I/view?usp=sharing](https://drive.google.com/file/d/1ICpjzepR5jzVw1CFAWq3Rqb6rhF64S5I/view?usp=sharing)

# Setting up the Image Internals

Then after composing the file, I added port 8080 to the firewall to ensure traffic through to the docker container. It was then all set for use with the basic IP address. After this, I ran "docker-compose up" within the directory to create and start the docker image. 

But if I wanted to use a domain name, I had to add it to the config.php file within the image. To do this, I ran the command "docker exec -it dockbase_app_1 /bin/bash" to access the shell inside the docker container. I then ran "apt update" to update the container, and then "apt install vim" so I could actually edit the config.php file that was located in a folder called "config" in the root directory. 

After this point, everything was working just fine and I could access the website by visiting docker01-zach:8080.