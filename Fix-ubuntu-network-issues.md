## Network issue when download
If there is issue with download files in wsl. Do below steps

### Open Ubuntu 
wsl

### on the ubuntu
sudo nano /etc/resolv.conf

#### add below config
nameserver 8.8.8.8

nameserver 1.1.1.1

#### Ctrl X, enter to save file