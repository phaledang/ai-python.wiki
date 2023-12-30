## Git
git clone https://github.com/Azure-Samples/aks-store-demo.git
## Az
### Verify you have the Microsoft.OperationsManagement and Microsoft.OperationalInsights providers registered on your subscription. 
These Azure resource providers are required to support [Container insights](https://learn.microsoft.com/en-us/azure/azure-monitor/containers/container-insights-overview). Check the registration status using the following commands:

`az provider show -n Microsoft.OperationsManagement -o table`

`az provider show -n Microsoft.OperationalInsights -o table`


### If they're not registered, register them using the following commands:


`az provider register --namespace Microsoft.OperationsManagement`

`az provider register --namespace Microsoft.OperationalInsights`

## Copilot
[[Copilot steps]]

## Sources:
https://learn.microsoft.com/en-us/azure/aks/tutorial-kubernetes-prepare-app

https://learn.microsoft.com/en-us/azure/aks/learn/quick-kubernetes-deploy-cli