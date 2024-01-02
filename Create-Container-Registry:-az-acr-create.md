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

<img width="433" alt="image" src="https://github.com/phaledang/ai-python/assets/22444241/00bbc0bc-724b-496c-aa48-3e5fedbbd1b3">