---
title: IBM Cloud Private
---

## Externí odkazy

[IBM Cloud Private Community Edition](https://github.com/IBM/deploy-ibm-cloud-private) - repozitář GitLabu  
[Hands-on time with IBM Cloud Private](https://www.ibm.com/blogs/bluemix/2018/03/demo-try-private-cloud-install-an-app/)  
[Deploy a cloud-native microservices application on IBM Cloud Private](https://www.ibm.com/cloud/garage/tutorials/cloudnative-microservices-cloud-private?task=3) - Tutorial  
[Kanál Slacku o ICP](https://ibm-cloud-tech.slack.com/messages/C2HQFDAET/)  

Produkt pro správu cloudu - jednoduchý webový portál.

## Instalace

Instalační balíček se stáhne z IBM Cloud Manager with OpenStack.

## Odinstalace

## Start/stop/status

service icm-deployer stop  
service icm-deployer start  
service icm-deployer status  
`cat /opt/ibm/cmwo/version/product.version` ... verze CMwO (Cloud Manager with OpenStack)  

## Komponenty

[prometheus](../sw/prometheus.html) ... pro monitorování  

## Cesty, soubory

`/opt/ibm/cmwo/chef-repo` ... repozitář Chefu  
`/opt/ibm/cmwo/cli/config/` ... soubory YAML – šablony Heat  
`/opt/ibm/cmwo/properties/cmwo_4.3.lic` ... licenční klíč  

## Příkazy a správa

`knife os manage deploy cloud your-icos-hybrid-cloud.yml` ... nasazení cloudu  
`knife node list` ... seznam regionálních serverů  
`knife node show FQDN` ... informace o regionálním serveru  

## Operace

[Změna typu](https://www.ibm.com/support/knowledgecenter/SST55W_4.3.0/liaca/liacaresizeopenstack.html) - CPU/MEM  

## Problémy, řešení potíží

[Kolekce protokolů a nastavení](http://www-01.ibm.com/support/docview.wss?uid=nas8N1020598), například pro podporu IBM  
[`qmgcollect.sh`](ftp://public.dhe.ibm.com/services/us/igsc/cloud/) ... [kolekce protokolů](http://www-01.ibm.com/support/docview.wss?uid=nas8N1020618) o ICM pro odeslání podpoře IBM
