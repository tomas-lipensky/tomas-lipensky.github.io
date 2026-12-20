---
title: HP Operations Manager
---

## Start/stop/status

PATH=$PATH:/opt/OV/bin # for AIX PATH=$PATH:/usr/lpp/OV/bin ... Přidá do cesty HPOM binárky  
ovc -status ... status jaký agenti běží  
ovconfget ... ukáže nastavení klienta  
ovpolicy -list -host SUPETL11 ... ukáže nastavení politiky  

## Lokace

/var/opt/OV/bin/instrumentation ... skripty  
/var/opt/pepsov/conf ... konfigurace
