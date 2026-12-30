---
title: IBM WebSphere plugin
---

## Externí odkazy

[trial verze WebSphere Plugin for WAS](http://www14.software.ibm.com/webapp/download/search.jsp?go=y&rs=wspwas)

## Cesty

`PLUGIN=/opt/IBM/HTTPServer/Plugin`

## Generování pluginu

`$PROFIL/bin/GenPluginCfg.sh` ... generování XML konfiguračního souboru pro plugin pro všechny webservery v profilu  
`$WAS/bin/GenPluginCfg.sh -propagate yes -node.name NODE -server.name AS -webserver.name W1` ... generování a propagace XML konfiguračního souboru pro plugin pro zadaný server
