## Dev Containers

The Dev Containers extension lets you use a [Docker container](https://docker.com/) as a full-featured development environment.
https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers
## Remote SSH

![image](https://github.com/phaledang/ai-python/assets/22444241/53d59a02-8004-4f3e-9a7a-961a1fc50f61)
![image](https://github.com/phaledang/ai-python/assets/22444241/3d477b42-c08c-49b2-91d5-30c238e1ce82)
![image](https://github.com/phaledang/ai-python/assets/22444241/b6cfac85-81d5-4844-b6c8-a96ab32f0f5f)

## References
* [https://code.visualstudio.com/docs/remote/ssh-tutorial](https://code.visualstudio.com/docs/remote/ssh-tutorial)
* [Linux](https://aka.ms/vscode-remote/ssh/ssh-server), 
* [Windows 10 / Server (1803+)](https://docs.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse), 
* [macOS](https://support.apple.com/guide/mac-help/allow-a-remote-computer-to-access-your-mac-mchlp1066/mac) 
* Create a [VM on Azure](https://docs.microsoft.com/azure/virtual-machines/linux/quick-create-portal?toc=%2fazure%2fvirtual-machines%2flinux%2ftoc.json).
* Getting started (https://aka.ms/vscode-remote/ssh/tutorial) 

If you have a simple SSH host setup, connect to it as follows:

* Press F1 and run the Remote-SSH: Open SSH Host... command.
* Enter your user and host/IP in the following format in the input box that appears and press enter: user@host-or-ip or user@domain@host-or-ip
* If prompted, enter your password (but we suggest setting up [key based authentication](https://aka.ms/vscode-remote/ssh/key-based-auth)).
* After you are connected, use File > Open Folder to open a folder on the host.
* You can press F1 to bring up the Command Palette and type in Remote-SSH for a full list of available commands.
