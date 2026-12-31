---
title: IBM Cloud
---

## Odkazy

[softlayer](softlayer)  
[bluemix](bluemix)  
[https://www.ibm.com/cloud/](https://www.ibm.com/cloud/) ... IBM Cloud  

## Portal

[https://console.bluemix.net/](https://console.bluemix.net/) ... portál IBM Cloudu (bývalá komponenta BlueMix)  
[https://control.softlayer.com](https://control.softlayer.com) ... portál SoftLayeru, součást IBM Cloudu  
[http://www.softlayer.com/VPN-Access](http://www.softlayer.com/VPN-Access) ... rozcestník na geografické weby umožňující VPN přístup  

### Lockbox - jen pro bare-metal stroje zřízené před rokem 2014

místo pro ukládání souborů dostupných ze služeb SL.  
příklad nahrání obrazu OS do Lockboxu a instalace vlastního OS: [http://www.benmccann.com/custom-os-install-softlayer/](http://www.benmccann.com/custom-os-install-softlayer/)  

### IPMIView

Nástroj pro vzdálené připojení k SL a správu strojů, vzdálené připojení ke KVM, [připojení obrazu ISO atd.](http://knowledgelayer.softlayer.com/procedure/mount-iso-bare-metal-server).

### Bluemix

[https://clis.ng.bluemix.net/](https://clis.ng.bluemix.net/) ... CLI API download  
`./install_bluemix_cli` ... instalace CLI API bx  
`bx -v` ... zobrazí verzi bx CLI API  
`bx api https://api.eu-gb.bluemix.net` ... výběr regionu, ve kterém budu pracovat (UK)  
`bx login -sso -u USER -o ORG -s PROS` ... přihlášení uživatele USER, organizace ORG, prostoru PROS  
`bx iam spaces` ... seznam prostorů (seskupení aplikací)  
`bx iam space-create cloud-4-dev` ... vytvoří nový prostor pro aplikace  
`bx target` ... ukáže aktuální umístění (účet, organizace, prostor)  
`bx target -s cloud-4-dev` ... změní prostor na cloud-4-dev  
`bx iam org ORG` ... ukáže informace o organizaci včetně kvót  

#### Aplikace

`bx app push` ... nahraje aplikaci v aktuálním adresáři  
`bx app list` ... seznam aplikací v aktuálním prostoru  
`bx app show APP1` ... informace o aplikaci APP1  
`bx app logs APP1 --recent` ... ukáže poslední logy aplikace  
`bx app stop APP1` ... zastaví aplikaci APP1  
`bx app start APP1` ... spustí aplikaci APP1  
`bx app delete APP1` ... smaže aplikaci  

#### Služby

`bx service offerings` ... seznam nabídek  
bx service create language_translator lite "Language Translator-x1"  
bx service list  
bx service bind APP1 "Language Translator-x1"  
`bx app restage APP1` ... překompiluje aplikaci pro novou službu  

### Routy

`bx app routes` ... seznam  

### Cloud Foundry

`cf target -o "tomas.lipensky@cz.ibm.com" -s "cloud-4-dev"` ... přepne do nového prostoru  

[ftp://ftp.supermicro.com/utility/IPMIView/](ftp://ftp.supermicro.com/utility/IPMIView/) ... stažení IPMIView, heslo k připojení viditelné v portálu [zde](http://knowledgelayer.softlayer.com/procedure/view-ipmi-credentials)  

#### API

[softlayer.github.io](https://softlayer.github.io/) - portal Softlayeru na githubu k API  
[API k Perlu](https://github.com/softlayer/softlayer-api-perl-client)  
[API k Pythonu](http://softlayer-python.readthedocs.io/en/latest/install.html)  
[Použití slcli](https://softlayerslayers.wordpress.com/api/command-line-interface/)  
[http://sldn.softlayer.com/reference/](http://sldn.softlayer.com/reference) ... popis příkazů API  
[Použití API pomocí HTTPS](http://stackoverflow.com/questions/35171114/load-from-private-image-in-softlayer)  

#### Bare Metal servers

Pro vzdálený přístup ke správě serverů se používá: [BMC Client Management](https://docs.bmc.com/docs/display/public/BCM120/Introducing+Remote+Management)
