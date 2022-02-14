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
`version: "3.9"
    
services:
  db:
    image: mysql:5.7
    volumes:
      - db_data:/var/lib/mysql
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: somewordpress
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress
    
  wordpress:
    depends_on:
      - db
    image: wordpress:latest
    volumes:
      - wordpress_data:/var/www/html
    ports:
      - "8000:80"
    restart: always
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress
      WORDPRESS_DB_NAME: wordpress
volumes:
  db_data: {}
  wordpress_data: {}`

