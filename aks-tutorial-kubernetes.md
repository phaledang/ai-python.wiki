## Git
git clone https://github.com/Azure-Samples/aks-store-demo.git
## Az
### Using Cloudshell
Go to [Azure](https://portal.azure.com/) , click on icon cloud shell to open Azure cloudshell
<img width="508" alt="image" src="https://github.com/phaledang/ai-python/assets/22444241/13c8096a-889d-4111-916b-bc13f18540ce">

### Verify you have the Microsoft.OperationsManagement and Microsoft.OperationalInsights providers registered on your subscription. 
These Azure resource providers are required to support [Container insights](https://learn.microsoft.com/en-us/azure/azure-monitor/containers/container-insights-overview). Check the registration status using the following commands:

`az provider show -n Microsoft.OperationsManagement -o table`

`az provider show -n Microsoft.OperationalInsights -o table`

<img width="640" alt="image" src="https://github.com/phaledang/ai-python/assets/22444241/c3f85e26-e8da-45bb-b715-2321d31b4ff0">

### If they're not registered, register them using the following commands:


`az provider register --namespace Microsoft.OperationsManagement`

`az provider register --namespace Microsoft.OperationalInsights`

### Create resources

az login

az group create --name myResourceGroup --location eastus

az aks create -g myResourceGroup -n myAKSCluster --enable-managed-identity --node-count 1 --enable-addons monitoring --enable-msi-auth-for-monitoring  --generate-ssh-keys
Argument '--enable-msi-auth-for-monitoring' is in preview and under development. Reference and support levels: https://aka.ms/CLI_refstatus
## View resources on https://portal.azure.com/
<img width="619" alt="image" src="https://github.com/phaledang/ai-python/assets/22444241/9ed86f4c-2c21-4f26-9c04-243da2a0e64f">

<img width="616" alt="image" src="https://github.com/phaledang/ai-python/assets/22444241/862202fb-bf3a-4020-887d-209a7135368b">


## Copilot
[[Copilot steps]]

## Sources:
https://learn.microsoft.com/en-us/azure/aks/tutorial-kubernetes-prepare-app

https://learn.microsoft.com/en-us/azure/aks/learn/quick-kubernetes-deploy-cli