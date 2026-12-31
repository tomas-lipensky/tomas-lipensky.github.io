---
title: Azure ARM
---

[http://armviz.io/](http://armviz.io/) – grafické zobrazení ARM šablony + editor  
[ARM template](https://docs.microsoft.com/en-us/azure/templates/)  
[ARM – funkce pro řetězce znaků](https://docs.microsoft.com/en-us/azure/azure-resource-manager/templates/template-functions-string)  
[for-each loop](https://docs.microsoft.com/en-us/azure/azure-resource-manager/templates/copy-resources) aneb copy  
[Nested šablony](https://docs.microsoft.com/en-us/azure/azure-resource-manager/templates/deploy-to-resource-group) aneb deploy do jiné RG, subskripce atd.  

## Příkazy

`az deployment group what-if --resource-group rginappserviceSTGEA --name inappnotificationstgea-blob-privlink --template-file ../../ArmTemplates/private_link.json --parameters @inappnotificationstgea-blob-privlink.json` ... testové spuštění deploye, napíše, co chce udělat  
`az deployment group create --resource-group rginappserviceSTGEA --name inappnotificationstgea-blob-privlink --template-file ../../ArmTemplates/private_link.json --parameters @inappnotificationstgea-blob-privlink.json` ... provede deployment  
