This step is done on the WSL2 Ubuntu. 
Open the ubuntu from start menu
# Add Docker's official GPG key:
* `sudo apt-get update`
* `sudo apt-get install ca-certificates curl gnupg`
* `sudo install -m 0755 -d /etc/apt/keyrings`
* `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg`
* `sudo chmod a+r /etc/apt/keyrings/docker.gpg`


# Add the repository to Apt sources:
`echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null `

sudo apt-get update 
`
## apt install docker-ce docker-ce-cli containerd.io
`sudo apt-get install docker-ce docker-ce-cli containerd.io`

## Add user group
`sudo usermod -aG docker $USER`


Steps I followed
For simplicity, I ran the following commands on Ubuntu 20.04 to setup Docker Engine on my machine.

sudo apt-get update

`sudo apt-get install \
 apt-transport-https \
 ca-certificates \
 curl \
 gnupg \
 lsb-release`

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg`

`echo \
 "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
 $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null`

sudo apt-get update

sudo apt-get install docker-ce docker-ce-cli containerd.io

sudo service docker start

sudo groupadd docker

sudo usermod -aG docker $USER

newgrp docker

Run Docker Commands
At this point you should have a fully operation Docker Engine installed running on Ubuntu under WSL2. You can check this by trying to run the hello-world image from Docker Hub.
docker run hello-world

From <https://jflower.co.uk/install-docker-engine-without-docker-desktop-on-windows/> 


## References
* [https://docs.docker.com/engine/install/ubuntu/](https://docs.docker.com/engine/install/ubuntu/)
* [https://gist.github.com/adamltyson/4f502bb326d69e845a92a934e23642e6](https://gist.github.com/adamltyson/4f502bb326d69e845a92a934e23642e6)
* https://jflower.co.uk/install-docker-engine-without-docker-desktop-on-windows/