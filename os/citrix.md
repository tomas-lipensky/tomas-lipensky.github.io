---
title: Citrix
---

## Citrix client

### Příkazy

`/opt/Citrix/ICAClient/wfica -desc "GEMB Remote desktop II"` ... připojí se k serveru definovanému tímto popisem v `appsrv.ini`  
`/opt/Citrix/ICAClient/wfica a.ica` ... připojí se k serveru definovanému v tomto souboru  
`/opt/Citrix/ICAClient/wfmgr` ... manažer uložených spojení  

### Konfigurační soubory

`~/.ICAClient/wfclient.ini` ... obecné chování Citrix klienta  
`~/.ICAClient/appsrv.ini` ... nastavení záložek na vzdálené Citrix servery  
`*.ica` ... soubory obsahující `wfclient` a `appsrv` část pro 1 konkrétní připojení – většinou se obdrží z webu  

[Parametr v ICA souborech na nemazání souboru po spuštění](http://kb.mit.edu/confluence/display/istcontrib/How+to+make+a+Citrix+ICA+file+permanent)
