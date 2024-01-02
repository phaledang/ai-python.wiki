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

![image](https://github.com/phaledang/ai-python/assets/22444241/17106c40-fc56-49f1-ad3c-13efdb624f0a)

![image](https://github.com/phaledang/ai-python/assets/22444241/2df2676f-a554-4ad4-bdfe-5e7d498d97b8)



