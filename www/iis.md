---
title: iis
---

## Start/stop/status

`iisreset /start` ... start IIS  
`iisreset /restart` ... restart IIS  
`iisreset /stop` ... stop IIS  
`net stop WAS` ... stop Windows Process Activation Service (WAS) a W3SVC  
`net start W3SVC` ... start IIS – WAS + W3SVC  

## Konfigurace

`https://docs.microsoft.com/en-us/iis/configuration/` ... dokumentace ke konfiguraci (`web.config`)  

## Logy

`C:\Windows\System32\LogFiles\HTTPERR\httperr28.log`  
`C:\Windows\system32\inetsrv\appcmd.exe list config | select-string "logFile.*directory"`  
`Get-EventLog Application | where Source -like "w3*"`  
`Get-EventLog Application | where Source -like ".NET*"`  
`Get-WinEvent -LogName Microsoft-IIS-Configuration/Administrative | select -first 10`  
`Get-WinEvent -LogName Microsoft-IIS-Configuration/Operational | select -first 10`  

## Příkazy

`dir IIS:\AppPools\MyAppPool\WorkerProcesses\ | % { Stop-Process -id $_.processId }` ... zabije všechny workery  
`cd c:\windows\system32\inetsrv; .\appcmd list wp` ... seznam workerů  
`cd c:\windows\system32\inetsrv; .\appcmd.exe list site` ... seznam asociovaných URL  
`cd c:\windows\system32\inetsrv; .\appcmd.exe list app` ... seznam asociovaných aplikací  
`cd c:\windows\system32\inetsrv; .\appcmd.exe list apppool` ... seznam asociovaných aplikačních poolů  
`cd c:\windows\system32\inetsrv; .\appcmd.exe list module` ... seznam IIS modulů  
`cd c:\windows\system32\inetsrv; .\appcmd.exe list vdir` ... seznam asociovaných virtuálních adresářů  
`cd c:\windows\system32\inetsrv; .\appcmd list requests` ... seznam HTTP requestů  
`cd c:\windows\system32\inetsrv; .\appcmd list requests /elapsed:5000` ... seznam HTTP requestů delších než 5 sekund  
`gwmi -NS 'root\WebAdministration' -class 'WorkerProcess' | select AppPoolName,ProcessId` ... seznam workerů  
`.\appcmd.exe list config -section:webFarms` ... výpis všech load balancer prvků  
`.\appcmd.exe list config -section:system.webServer/rewrite/globalRules`  
`.\appcmd.exe list config | select-string "^<"` ... seznam všech základních sekcí konfigurace  
`.\appcmd.exe set config -section:webFarms /+"[name='$($farm.name)']" /commit:apphost` ... vytvoření web farmy  
`.\appcmd.exe set config "sonarqube" -section:httpRuntime /-maxRequestLength` ... odebere atribut maxRequestLength ze sekce httpRuntime  
`.\appcmd.exe set config -section:httpRuntime /maxRequestLength:102400` ... přidá/změní atribut maxRequestLength s hodnotou 102400  
`.\appcmd.exe set config -section:system.webServer/security/requestFiltering /requestLimits.maxAllowedContentLength:"104857600"` ... změní/přidá klíč a atribut  

## PowerShell

`Get-LocalIISSite` ... informace o Site  
`Get-WebConfigurationProperty -Filter "//defaultDocument/files/add" -PSPath "IIS:\Sites\Default Web Site" -Name "value"`  
`(get-WebConfiguration -Filter "/webFarms").Collection` ... ukáže web farmy  
`get-WebConfigurationProperty -PSPath 'MACHINE/WEBROOT/APPHOST' -Filter "webFarms/webFarm[@name='AsiaAdmin']/applicationRequestRouting" -name 'healthCheck'` ... ukáže vlastnosti healthchecku  
`Get-WebAppPoolState` ... stav aplikačních poolů  
`Get-WebBinding` ... ukáže porty navázané na IIS  
`Get-WebCentralCertProvider` ... certifikační poskytovatel  
`Get-WebConfigFile` ... konfigurační soubor  
`Get-WebGlobalModule` ... seznam modulů a odpovídajících knihoven DLL  
`Get-WebHandler`  
`Get-WebManagedModule`  
`Get-Website` ... seznam webových sitů  
`Get-WebBinding -Port 80 -HostHeader ping -Name default | Remove-WebBinding` ... odstraní binding
