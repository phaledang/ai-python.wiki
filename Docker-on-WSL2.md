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

## References
* [https://docs.docker.com/engine/install/ubuntu/](https://docs.docker.com/engine/install/ubuntu/)
* [https://gist.github.com/adamltyson/4f502bb326d69e845a92a934e23642e6](https://gist.github.com/adamltyson/4f502bb326d69e845a92a934e23642e6)