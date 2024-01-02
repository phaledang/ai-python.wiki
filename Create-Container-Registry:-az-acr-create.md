## Using Azure cloud shell
az login

az aks install-cli

az group create --name myResourceGroup --location eastus

az acr create --resource-group myResourceGroup --name mycontainerregistry --sku Basic

az acr login --name mycontainerregistry
 
resourceGroup=myResourceGroup

registryName=letestazureregistry

az acr create --name $registryName --resource-group $resourceGroup --sku Basic --admin-enabled true

### Copy results from output:
 "loginServer": "letestazureregistry.azurecr.io",
  "name": "letestazureregistry",

<img width="427" alt="image" src="https://github.com/phaledang/ai-python/assets/22444241/4344bda1-e80f-4583-a2e0-4cc84123a9db">
