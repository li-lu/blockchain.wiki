# Ubuntu installation
## Make ifconfig work
$ sudo apt install net-tools
## Install SSH server
in order to make Putty able to connect, you need install SSH server on the accessed server first.
$ sudo apt install opensshserver
## Install Python3
$ sudo apt-get install python3
## Install MySql
$ sudo apt-get install mysql-server
$ mysql -u root -p{password}
## Install node.js
$sudo apt-get install nodejs
## Install Docker
$sudo apt-get install -y docker.io
$ sudo docker info
## Install Centos 
$ sudo docker pull centos:latest
$ sudo docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
centos              latest              ff426288ea90        5 weeks ago         207 MB
### Run Centos 
sudo docker run -it centos /bin/bash
## Install Docker compose
$sudo apt install docker-compose
