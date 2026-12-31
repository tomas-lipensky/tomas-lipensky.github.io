---
title: Azure CLI
---

## Azure CLI

`az login` ... připojení k Azure  
`az account list --output table` ... seznam předplatných  
`az account set --subscription "Testování"` ... výběr předplatného  
`az account list-locations` ... seznam lokací  
`az account show` ... ukáže, kde jsem připojený  
`az account show --query id` ... ukáže jenom subscription ID, kde jsem připojený  
`az rest --method get --url "https://management.azure.com/subscriptions/XYZ/providers/Microsoft.Authorization/roleAssignmentScheduleRequests?api-version=2020-10-01"` ... PIM  

## VM

`az vm list` ... seznam VM  
`az vm list --query [*].[name,resourceGroup]` ... seznam jen jmen a RG, výpis v tabulce  
`az account list-locations` ... seznam datacenter/lokací  
`az group create --name mojeRG --location eastus` ... vytvoří nový resource group  
`az vm image list` ... seznam obrazů  
`az vm create --resource-group RGtlipensky --name VMtlipensky --size Standard_B1s --image UbuntuLTS --admin-username azureuser --generate-ssh-keys` ... vytvoří VM  
`az vm delete --resource-group RGtlipensky --name VMtlipensky`  
`az account list-locations` ... seznam všech lokací  
`az vm extension set --resource-group RG --vm-name VM --name IaaSDiagnostics --settings public-settings.json` ... nastavení rozšířujících metrik pro monitoring a statistiky  
`az vm run-command invoke -g RGSquidEA -n SquidEA02 --command-id RunShellScript --scripts 'hostname'` ... spuštění Linux příkazu na VM  

### Konfigurace diagnostického nastavení

`$DS=az vm diagnostics get-default-config --is-windows-os | ConvertFrom-Json`  
`$DS.storageAccount="satlipensky"`  
`$storage_sastoken=az storage account generate-sas --account-name satlipensky --expiry 2037-12-31T23:59:00Z --permissions wlacu --resource-types co --services bt -o tsv`  
`convertTo-Json -InputObject $DS -Depth 9 -Compress > config.json`  
`az vm diagnostics set --settings json.json --resource-group RGtlipensky --vm-name VMtlipensky`  

## Storage account

`az storage account create --name satlipensky --resource-group RGtlipensky` ... vytvoří storage account  

## Resource

`az resource show --id "$ID" --query [id,location] --o tsv`  

## AAD aplikace

`az ad app create --display-name "MyBuildTestApp1" --homepage "http://localhost/MyBuildTestApp1" --password "VerySecureLongStringHereToRepresetTheSecretForTheApp" --identifier-uris http://localhost/MyBuildTestApp1` ... vytvoří AD aplikaci  
`az ad sp create-for-rbac -n "postman_ucet"` ... vytvoří service principal s mými právy  
`az ad sp reset-credentials --name "postman_ucet"` ... resetne heslo  
`az ad sp create --id "bbbddd-aaa-43d0-8c34-b6ef52581b41"` ... vytvoří Service Principal pro zrovna vytvořenou aplikaci  
[`az role assignment create`](https://docs.microsoft.com/en-us/cli/azure/role/assignment) `--assignee-object-id "dad4c094-1d9b-499c-9b38-71ce9eb7b4c8" --role "Reader" --scope "/subscriptions/00000"` ... přidá roli Reader pro uživatele Service Principal ve zmíněném subscription  
`az login --service-principal --username "bbbddd-aaa-43d0-8c34-b6ef52581b41" --password "VerySecureLongStringHereToRepresetTheSecretForTheApp" --tenant "e46bc88e-1a4b-44ff-a158-1b9f7eb4561e" --allow-no-subscriptions` ... připojí se do Azure s kredenciemi Service Principal  

## Síť

`az network public-ip list` ... seznam veřejných IP adres  
`az network lb outbound-rule create --address-pool MyAddressPool --frontend-ip-configs myfrontendoutbound --idle-timeout 5 --lb-name MyLb --name MyOutboundRule --outbound-ports 10000 --protocol Udp --resource-group MyResourceGroup` ... nastaví outbound pravidlo  

## AKS - Azure Kubernetes Service

<https://docs.microsoft.com/en-us/azure/aks/ssh> – způsob připojení na AKS node  
`az aks create --resource-group myResourceGroup --name myAKSCluster --node-count 1 --enable-addons monitoring --generate-ssh-keys` ... vytvoří AKS cluster  
`az aks install-cli` ... stáhne a nainstaluje `kubectl`  
`az aks get-credentials --resource-group myResourceGroup --name myAKSCluster` ... stáhne a nainstaluje kredence do `kubectl` (`~/.kube/config`)  
`az aks browse --resource-group myResourceGroup --name myAKSCluster` ... vytvoří tunel do Web GUI pro `kubectl`  

## ACR - Azure Container Registry

`az login --identity` ... připojení do AZ  
`az acr login --name ManiTempRegistry` ... připojí se k ACR  
`az acr list` ... seznam registrů  
`docker pull manitempregistry.azurecr.io/hello-world:01` ... stáhne obraz z registru do Dockeru
