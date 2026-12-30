---
title: WebSphere Message Broker
---

Původní produkt byl MQ Series Integrator

`dspmq` ... ukáže queue managery  
`mqsilist ?` ... help k příkazu  
`mqsilist` ... ukáže infrastrukturu brokeru  
`mqsilist MB65` ... info o brokeru  
`mqsilist MB65 -e EG3` ... info o skupině, seznam BARů atd.  
`mqsilist DEVBROKER -d2` ... více informací o brokeru  
`ps -ef | grep bib`  
- bipservice 1 pro cfgmgr 1 pro brk, bipbroker, bipconfigmgr, biphttplistener, DataflowEngine – execution group  
`mqsidmgr???trace`  
`mqsichangetrace DEVBROKER -t -e EXGRP -l debug -r` ... změní trasování u DEVBROKERa, ex. sk. EXGRP na debug a resetne trasování  
`mqsireporttrace DEVBROKER -t -e EXGRP` ... ukáže úroveň trasování u DEVBROKERa, ex. sk. EXGRP  
`mqsichangeproperties DEVBROKER -e EXGRP -o ComIbmJVMManager -n jvmDebugPort -v 9997` ... nastaví debug port  
`mqsibackupconfig QM65 -d /home/brk6 -a a.zip`  
`mqsireportflowstat DEVBROKER -e default -s -g -j` ... ukáže statistiky toku zpráv  
`setmqout?`  
`mqsicreatebroker MBNAME -i USER -a HESLO -q QM65_qmanager -n WBRK` ... vytvoří brokera MBNAME přístupného pod uživatelem USER, heslo HESLO připojeného na MQ manažera QM65_qmanager  
`mqsideletebroker BROKERNAME` ... smaže brokera  
`mqsichangebroker DEVBROKER -g 60 -k 15` ... změní timeout z 300 na 60 a config delay z 60 na 15  
`mqsichangebroker DEVBROKER -s active` ... aktivuje bezpečnost (ACL) u brokeru  
`mqsireportbroker DEVBROKER` ... ukáže vlastnosti brokera  
`mqsibackupbroker DEVBROKER -d C:\MQSIBroker` ... zazálohuje brokera  
`mqsicreateexecutiongroup DEVBROKER -e EXGRP1` ... vytvoří exekuční skupinu EXGRP1 v brokeru DEVBROKER  
`mqsicreateexecutiongroup -i localhost -p 1416 -q DEVQMGR -b DEVBROKER -e DEVEX3`  
`mqsicreateexecutiongroup -i localhost -p 1415 -q QM61 -w 300` ... nespustí se, dokud nenadeployujeme nějaký bar – hodí chybu  

`mqsideploy -i localhost -p 1415 -q QM61 -w 300 -b MB65 -a pager.bar`  
`mqsideploy -i localhost -p 1416 -q DEVQMGR -b DEVBROKER -e DEVEX3 -a Admin1.bar` ... nadeployujeme BAR soubor do exekuční skupiny  
`mqsireadbar -a Admin1.bar` ... ukáže obsah BAR souboru  
`mqsideploy -i localhost -p 1416 -q DEVQMGR -b DEVBROKER -e DEVEX3 -d Admin1` ... odstraní BAR Admin1 z exekuční skupiny  

`mqsistartmsgflow -i localhost -p 1415 -q QM65 -w 300 -B MB65 -e EG3 -m DEFINED_FLOW` ... spustí message flow DEFINED_FLOW  
`mqsistartmsgflow -i localhost -p 1415 -q QM65 -w 300 -B MB65 -e EG3` ... spustí všechny message flow  
`mqsistopmsgflow -i localhost -p 1415 -q QM65 -w 300 -B MB65 -e EG3 -m DEFINED_FLOW` ... zastaví message flow  
`mqsistopmsgflow -i localhost -p 1415 -q QM65 -w 300 -B MB65 -e EG3` ... zastaví všechny message flow  
`mqsireload MB65 -e EG3` ... znovu načte execution groupy  
`mqsilistaclentry`  
`mqsimode -i localhost -p 1415 -q QM65 -w 300`  
`lslpp -a | grep mqsi`  
`mqsivp` ... installation verification  
`/opt/IBM/mqsi/6.1/bin/mqsiprofile` ... nadefinované proměnné potřebné pro běh brokeru  
`mqsistop` ... zastaví config managera  
`mqsiservice -v` ... ukáže verzi brokeru  
`mqsicvp DEVBROKER` ... otestuje brokera  

`mqsisetsecurity` ... nástroj na konfiguraci bezpečnosti  
`mqsiserdbparms` ... nastavení hesla do DB a jiné parametry  

`mqsichangebroker BROKERNAME -s active` ... zapne autentifikaci v Brokeru  
`mqsiwebuseradmin BROKERNAME -c -u USER -a PASSWD -r` ... nastaví autentifikaci k webovému přístupu k Brokeru v MB 8+ (port 4414)

## Web services

"Service requester" se zeptá "Service registry" pomocí WSDL (Web Service Description Language). V "Service registry" jsou služby uložené v UDDI (Universal Descriptor, Discovery and Integrator). Ten odpoví a klient najde poskytovatele.
WebSphere Registry and Repository - "Directory Service" = "Service Registry"
