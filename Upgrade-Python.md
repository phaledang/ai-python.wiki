# Source
https://www.python.org/downloads/source/
# Upgrate Python
## Check version
```
 python --version
```
## On WSL
```
sudo apt update && sudo apt upgrade -y
            
sudo apt install -y build-essential libssl-dev libffi-dev python3-dev \
  zlib1g-dev libncurses5-dev libgdbm-dev libnss3-dev libreadline-dev \
  libsqlite3-dev libbz2-dev liblzma-dev tk-dev

cd /usr/src
sudo wget https://www.python.org/ftp/python/3.12.9/Python-3.12.9.tgz
sudo tar -xvf Python-3.12.9.tgz

cd Python-3.12.9

sudo ./configure --enable-optimizations
sudo make -j$(nproc)

sudo make altinstall

```

## On Windows
Go to download page
https://www.python.org/downloads/windows/