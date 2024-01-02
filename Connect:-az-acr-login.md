### Using Azure Cloud shell
registryName=letestazureregistry

az acr login --name $registryName

### Using powershell
$registryName='letestazureregistry'

az acr login --name $registryName