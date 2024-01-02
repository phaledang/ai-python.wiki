# Using Az powershell
## Go to the source folder
Cd "C:\le\code\practice\NetDocker2\NetDocker2"

## Login
az login

az aks install-cli

az acr login --name $registryName

##  az acr build 
$loginServer='letestazureregistry.azurecr.io'
$registryName="letestazureregistry"

az acr build --image sample/letestdocker:v1 --registry $registryName --file Dockerfile .

![image](https://github.com/phaledang/ai-python/assets/22444241/67b6caef-47ac-4c5f-b498-778a529c992c)

