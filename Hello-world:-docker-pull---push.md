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


docker pull mcr.microsoft.com/hello-world

docker tag mcr.microsoft.com/hello-world <login-server>/hello-world:v1

docker tag mcr.microsoft.com/hello-world letestazureregistry.azurecr.io/hello-world:v1

docker push letestazureregistry.azurecr.io/hello-world:v1
![image](https://github.com/phaledang/ai-python/assets/22444241/badf1f2f-9822-45c2-9f77-49c3866a61a6)
