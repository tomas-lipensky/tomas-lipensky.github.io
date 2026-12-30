---
title: IBM HTTP Server
---

`$IHS` ... cesta k IHS, většinou `/opt/IBM/HTTPServer`

## Externí odkazy

[trial IHS 7 download](http://www14.software.ibm.com/webapp/download/product.jsp?s=p&id=RBAR-5LER2T)  
[Download of latest IHS](http://www-03.ibm.com/software/products/us/en/http-servers)  

## Start/stop

`$IHS/bin/apachectl start`  
`$IHS/bin/apachectl stop`  
`/usr/sbin/apachectl configtest`

## Konfigurace

`htpasswd "$IHS/conf/admin.passwd" ihsadmin` ... změna hesla uživatele `ihsadmin`
