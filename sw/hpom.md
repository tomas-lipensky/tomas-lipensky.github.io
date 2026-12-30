---
title: HP Operations Manager
---

## Start/stop/status

`PATH=$PATH:/opt/OV/bin` # pro AIX `PATH=$PATH:/usr/lpp/OV/bin` ... přidá do cesty HPOM binárky  
`ovc -status` ... status, jací agenti běží  
`ovconfget` ... ukáže nastavení klienta  
`ovpolicy -list -host SUPETL11` ... ukáže nastavení politiky  

## Lokace

`/var/opt/OV/bin/instrumentation` ... skripty  
`/var/opt/pepsov/conf` ... konfigurace
