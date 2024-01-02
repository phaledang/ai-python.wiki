# Using Az powershell
## Go to the source folder
Cd "C:\le\code\practice\NetDocker2\NetDocker2"

## Install
az aks install-cli

## Login
az login

az acr login --name $registryName

##  variable 
$loginServer='letestazureregistry.azurecr.io'

$registryName="letestazureregistry"

##  docker pull

docker pull mcr.microsoft.com/hello-world

## docker  tag

docker tag mcr.microsoft.com/hello-world <login-server>/hello-world:v1

docker tag mcr.microsoft.com/hello-world letestazureregistry.azurecr.io/hello-world:v1

## docker  push 

docker push letestazureregistry.azurecr.io/hello-world:v1

## docker run
$loginServer='letestazureregistry.azurecr.io'

docker run $loginServer/hello-world:v1


![image](https://github.com/phaledang/ai-python/assets/22444241/17106c40-fc56-49f1-ad3c-13efdb624f0a)

![image](https://github.com/phaledang/ai-python/assets/22444241/2df2676f-a554-4ad4-bdfe-5e7d498d97b8)

![image](https://github.com/phaledang/ai-python/assets/22444241/c24a0555-5eac-4b15-bb96-5d22a46a9655)


