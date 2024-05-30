## Network issue when download
If there is issue with download files in wsl. Do one of below approach:
## Approach 1
### Open Ubuntu 
wsl

### on the ubuntu
sudo nano /etc/resolv.conf

#### add below config
nameserver 8.8.8.8

nameserver 1.1.1.1

#### Ctrl X, enter to save file

## Approach 2: update .wslconfig file in C:\Users\<current user>
[wsl2]
memory=12GB
swap=18GB

[experimental]
autoMemoryReclaim=gradual
sparseVhd=true
networkingMode=NAT
autoProxy=true
dnsTunneling=true # Here
useWindowsDnsCache=true # Here
hostAddressLoopback=true # Here
bestEffortDnsParsing=true # Here


## References
https://learn.microsoft.com/en-us/windows/wsl/wsl-config
