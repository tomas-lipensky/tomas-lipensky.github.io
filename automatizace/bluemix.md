---
title: Bluemix
---

[https://clis.ng.bluemix.net/](https://clis.ng.bluemix.net/) ... CLI API download  
`./install_bluemix_cli` ... instalace CLI API bx  
`bx -v` ... verzi bx CLI API  
`bx api https://api.eu-gb.bluemix.net` ... výběr regionu pod kterým budu pracovat (UK)  
`bx login -sso -u USER -o ORG -s PROS` ... přihlášení pod uživatelem USER, organizace ORG, prostor PROS  
`bx iam spaces` ... seznam prostorů (seskupení aplikací)  
`bx iam space-create cloud-4-dev` ... vytvoří nový prostor pro aplikace  
`bx target` ... ukáže aktuální umístění (účet, organizace, prostor)  
`bx target -s cloud-4-dev` ... změní prostor na cloud-4-dev  
`bx iam org ORG` ... ukáže info o organizaci včetně kvót  

## aplikace

`bx app push` ... nahraje aplikaci v aktuálním adresáři  
`bx app list` ... seznam aplikací v aktuálním prostoru  
`bx app show APP1` ... informace o aplikaci APP1  
`bx app logs APP1 --recent` ... ukáže poslední logy aplikace  
`bx app stop APP1` ... zastaví aplikaci APP1  
`bx app start APP1` ... nastartuje aplikaci APP1  
`bx app delete APP1` ... smaže aplikaci  

## sluzby

`bx service offerings` ... seznam nabídek  
`bx service create language_translator lite "Language Translator-x1"`  
`bx service list`  
`bx service bind APP1 "Language Translator-x1"`  
`bx app restage APP1` ... překompiluje aplikaci pro novou službu  

## Routy

`bx app routes` ... seznam  

## Cloud foundry

`cf target -o "tomas.lipensky@cz.ibm.com" -s "cloud-4-dev"` ... přepne to nového prostoru
