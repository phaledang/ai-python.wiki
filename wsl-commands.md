## Using powershell to export wsl
### show list to get the name
wsl --list

output: Ubuntu-22.04 (Default)



### export
wsl --export <Distro> <FileName>

cd c:\le\export-wsl

wsl --export "Ubuntu-22.04" ".\leubuntu.zar"


