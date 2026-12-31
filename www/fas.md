---
title: FAS - Fredhopper Access Server
---

## Externí odkazy

[FAS](http://www.cse.chalmers.se/research/hats/node/150) (Fredhopper Access Server)  
[Článek a dokumentace k FAS](http://www.itu.dk/courses/DSDS/F2010/notes/j_kohne_thesis.pdf)  
[Brief introduction to FAS](http://www.hats-project.eu/node/150)  
[Oficiální (placená) dokumentace](https://www.fredhopper.com/learningcenter/display/learningcenter)  
[ETL](http://en.wikipedia.org/wiki/Extract,_transform,_load) Extract Transform Load proces  
[SDL Fredhopper](http://retailingtoday.com/article/sdls-cloud-based-solution-optimizes-online-shopping-experience) - článek  

## Fredhopper

Produkt Fredhopper - FAS je program, který umí našeptávat při psaní textu do vyhledávacího políčka, umí zobrazovat relevantní produkty atd., umí strukturovat URL tak,
aby vyhledávače uměly prohlédnout web (SEO) a umí reportovat data z Fredhopperu. Součástí Fredhopperu jsou:

- Program samotný - který obsahuje aplikační server - jboss (ale umí jet i pod jinými) a aplikaci samotnou

- Instance - jednotlivé "profily", instance mohou mít různé funkce a může běžet více instancí na jednom počítači
- Deployment Agent - Javovský program na snadnou administraci Fredhopperu a jeho instancí, transfer souborů, konfiguraci a instalaci
- Data Manager - Nástroj na ETL - import dat do FAS
- Business Manager - Web nástroj na business konfiguraci (business.xml, i18n - lokalizace, enrich.py, atd.)
- kitchen ... customizovatelný nástroj na import dat z DB do XML a poté do Derby DB
- qserver – spouštěný `$FAS/j2ee/jboss/bin/run.sh -c fas` – engine, který provádí vyhledávání položek z DB a indexu na základě webových požadavků (obecně z aplikace – WCS, WAS atd.)
- treebuilder – spouštěný `$FAS/bin/treebuilder -u catalog01 -U 0 -I 1` ... vytváří seznamy kategorií a přiřazuje k nim položky
- searchindexer – spouštěný `$FAS/bin/searchindexer -I 1` ... vytváří indexy z klíčových slov používaných v qserveru na vyhledávání v datech z DB
- xmlloader – spouštěný `$FAS/bin/xmlloader -I 1` ... nástroj na transformaci dat z XML z kitchen a import do treebuilderu, searchindexeru
- syncclient – spouštěný `$FAS/bin/syncclient -I 1 -s SYNCSERVERNAME -P PORT` ... nástroj na přijímání dat do LIVE qserveru obecně po indexaci
- reporting ... (reporting.pentaho.com) nástroj na reportování a statistiky vyhledávání

Každá instance obsahuje vlastní procesy. Tyto procesy jsou: searchindexer, xmlloader, treebuilder, syncclient, syncserver, reporting, qserver.

### Jednotlivý Start/Stop

`$FAS/bin/qserver` ... start qserveru  
`$FAS/bin/reporting` ... start reportingu  
`$FAS/bin/qserver stop` ... stop  
`$FAS/bin/reporting stop` ... stop  

`/home/fredhopper/instance01/FAS/j2ee/jboss/bin/run.sh -c fas`  
`/bin/sh bin/syncclient -I 1 -s BO1P01FRHS01 -P 8100`  

`/home/fredhopper/instance01/FAS/j2ee/jboss/bin/run.sh -c fas`  
`/home/fredhopper/instance01/FAS/bin/searchindexer -I 1`  
`/home/fredhopper/instance01/FAS/bin/treebuilder -u catalog01 -U 0 -I 1`  
`/home/fredhopper/instance01/FAS/bin/xmlloader -I 1`  

### Info

`ps -ef | grep java | awk -F"/" '{ a=1; for (i=1; i<=NF; i++) if ($(i) ~ "PRO") || ($(i) ~ "WORK") || ($(i) ~ "LIVE" a=i; } ; { if (a != 1) print ($a) }'` ... ukáže běžící instance  
`` ps -ef | grep java | sed 's/-classpath [^ ]*//g' | sed 's/-X[^ ]*//g' | sed 's/-D[^ ]*//g' | sed 's/\s\+/ /g' | sed -e 's/\S* \S* \S* \S* \S* \S* \S* *//' `` ... ukáže Java procesy bez parametrů  
`$INSTANCE/bin/get-qserver-port` ... port, na kterém běží qserver  
`$($FAS/bin/get-qserver-port) + 100` ... port, na kterém běží reporting  

## Deployment Agent

### Start/Stop/Status

Služba, která umožňuje ovládat jednotlivé instance a nabízí k tomu kromě klienta (deployment-agent-client) i webové rozhraní (`http://localhost:8177`).

`~/bin/fredhopper start/stop/status` ... start/stop/status Deployment agenta. Spustí: `~/bin/deployment-agent` nebo `~/bin/deployment-agent-client stop-agent`  
`~/bin/deployment-agent start/stop` ... nastartuje/zastaví DA pomocí `~/deployment-agent/bin/deployment-agent`  
`~/deployment-agent/bin/deployment-agent` ... spustí Java proces s com.fredhopper.deployment.agent.AgentBooter třídou  

### Ovládání a konfigurace pomocí Deployment agenta

`bin/deployment-agent-client` ... vypíše nápovědu k příkazům  
`bin/deployment-agent-client info` (`http://localhost:8177`) ... vypíše informace o instancích, verzi DA atd.  
`bin/deployment-agent-client environment` (`http://localhost:8177/environment`) ... seznam proměnných prostředí  
`bin/deployment-agent-client list-installations` (`http://localhost:8177/installation`) ... seznam instalací komponent (FAS, DM)  
`bin/deployment-agent-client describe-installation FAS` (`http://localhost:8177/installation/FAS`) ... ukáže, kde je komponenta nainstalována  
`bin/deployment-agent-client install` ... nainstaluje komponentu ze zdrojového kódu  
`bin/deployment-agent-client uninstall FAS` ... odinstaluje komponentu FAS  
`bin/deployment-agent-client list-instances` (`http://localhost:8177/instance`) ... seznam instancí  
`~/bin/deployment-agent-client list-processes INSTANCE` (`http://localhost:8177/instance/INSTANCE/process/`) ... seznam procesů dané instance  
`bin/deployment-agent-client list-universes LIVE1` ... seznam universe dané instance  
`~/bin/deployment-agent-client list-verbs INSTANCE qserver` (`http://localhost:8177/instance/INSTANCE/process/qserver`) ... seznam akcí/statusu  
`bin/deployment-agent-client describe-instance INSTANCE` (`http://localhost:8177/instance/INSTANCE`) ... vypíše podrobné informace o instanci, portech atd., pokud jede Deployment Agent  
`bin/deployment-agent-client get-option LIVE1 qserver_memory` ... vypíše přepínač qserver_memory z instance LIVE1  
`bin/deployment-agent-client set-option LIVE1 qserver_memory=2000` ... nastaví přepínač  
`bin/deployment-agent-client delete-option LIVE1 qserver_memory` ... smaže přepínač  
`bin/deployment-agent-client rename-instance LIVE1 LIVE2` ... přejmenuje instanci z LIVE1 na LIVE2  
`bin/deployment-agent-client create -I 3 LIVE1 FAS` ... vytvoří instanci č. 3 (jedoucí na portu 3*1000 + 7180) – LIVE1 v instalaci FAS  
`bin/deployment-agent-client remove LIVE1` ... smaže instanci LIVE1  
`bin/deployment-agent-client invoke LIVE1 qserver stop` (`http://localhost:8177/instance/LIVE1/process/qserver/verb/stop`) ... provede akci (stop) na daném procesu (qserver) a instanci (LIVE1)  
`bin/deployment-agent-client import-capture STAGING` ... import zálohy konfigurace  
`bin/deployment-agent-client export-capture STAGING` (`http://localhost:8177/instance/STAGING/capture`) ... export nastavení konfigurace instance STAGING  
`bin/deployment-agent-client list-jmx LIVE2 qserver` (`http://localhost:8177/instance/LIVE2/process/qserver/monitor`) ... seznam JMX objektů procesu qserver instance LIVE2  
`bin/deployment-agent-client list-jmx LIVE2 qserver mbeans.fredhopper.com:type=QServer` (`http://localhost:8177/instance/LIVE2/process/qserver/monitor/mbeans.fredhopper.com:type=QServer`) ... výpis atributů JMX objektu  
`bin/deployment-agent-client get-jmx LIVE2 qserver mbeans.fredhopper.com:type=QServer QServerState` (`http://localhost:8177/instance/LIVE2/process/qserver/monitor/mbeans.fredhopper.com:type=QServer/QServerState`) ... vypíše hodnotu atributu JMX objektu  
`bin/deployment-agent-client add-role STAGING FAS/staging.xml` ... přidá roli do instance STAGING z XML souboru  
`bin/deployment-agent-client list-roles STAGING` (`http://localhost:8177/instance/STAGING/role`) ... seznam rolí instance STAGING  
`bin/deployment-agent-client get-role STAGING staging` (`http://localhost:8177/instance/STAGING/role/staging`) ... popis role staging na instanci STAGING  
`bin/deployment-agent-client remove-role LIVE2 qserver` ... smaže roli qserver  
`bin/deployment-agent-client invoke-command LIVE1 stop` (`http://MA1FHORS01:8177/instance/LIVE1/role/qserver/stop`) ... vyvolá zastavení role na instanci LIVE1  
`curl http://localhost:8177/instance/INSTANCE/stop` ... zastaví celou instanci  
`http://localhost:8177/instance/NORTH_PRODREADY1/capture` ... uloží konfiguraci instance  
`~/bin/deployment-agent-client list-roles WEST_PRODREADY2` ... seznam rolí  
`bin/deployment-agent-client --location <HOST> get --instance <INSTANCE> config/java.options.<PROCESS> > tmp/java.options.txt` ... stáhne soubor z jiného serveru, na kterém běží DA  
`bin/deployment-agent-client --location FHORS01 put --instance LIVE1 config/java.options.qserver tmp/java.options.txt` ... pošle soubor na jiný server, na kterém běží DA  
`bin/deployment-agent-client --location FHORS01 delete --instance LIVE1 config/aaa` ... smaže soubor na jiném serveru, na kterém běží DA  

## Ostatní spustitelné soubory

`bin/chk-up LIVE1` ... zkontroluje každých 20 sekund dostupnost qserveru, indexy a upozorní na (ne)dostupnost a počet položek  
`bin/chk-publishing STAGING` ... zkontroluje datum business.xml pro publikace (v `data/business`)  
`bin/chk-valid-index LIVE1` ... zkontroluje indexy a podindexy instance LIVE1 oproti minimu čísla položek MINITEMS nastavených v `config/fasrc`. RC=0, pokud je položek více.  
`bin/ws-query localhost 12180 'fh_location=/companyitems/nl_NL/categories<{manutan_3074457345616669470_8563771665917835204}'` ... pošle dotaz na qserver a vrátí datum, čas, queryID, page_time, round_trip_time, query  
`bin/ws-query localhost 12180 '//company/de_CH&fh_secondid=7158312898563771665917839687'` ... další dotaz

```bash
~/bin/instance INSTANCE start/stop ... spustí nebo zastaví jednotlivou instanci na serveru. Spustí ~/bin/run-job jobs/ACTION-instance-with-variable.kjb -Didentifier=INSTANCE. INSTANCE je z:
ls ~/data/instances | grep _

~/bin reindex INSTANCE ... Vytvoření indexu - provede reindexování. Spustí ~/bin/run-job jobs/reindex-all-instances.kjb -Didentifier=$INSTANCE, kde INSTANCE je WORKSPACE1 nebo PRODREADY1 z
ls ~/data/instances | grep _

~/bin/fresh-index-to-live AREA_PRODREADY1 preprod ... Nasazení indexu na Query server PRODREADY. Spustí: ~/bin/run-job jobs/fresh-index-and-config-to-live.kjb -Didentifier=$INSTANCE -Dlive=$LIVE

~/bin/run-etl-job ... spustí ~/bin/data-manager-blocking-process etl kitchen $@
~/bin/run-job    ... spustí ~/bin/data-manager-blocking-process deployment kitchen $@
~/bin/data-manager-blocking-process ... spustí ~/bin/deployment-agent-client invoke $1 $2 start -DfileName=$3 -DlogLevel=basic $4+ a pak kontroluje každé 2 sekundy status, dokud není STOPPED (~/bin/deployment-agent-client invoke $1 $2 status)
~/bin/deployment-agent-client ... spustí ~/deployment-agent/bin/deployment-agent-client $@
~/deployment-agent/bin/deployment-agent-client ... spustí Java proces s třídou com.fredhopper.deployment.client.CLIMain
```

### Role

Role je definice procesů, které se spouštějí či zastavují při spuštění instance. Zdá se, že existují pouze při existenci Deployment Agenta.  
`lynx http://localhost:8177/instance/INSTANCE/role`  
`ls $INSTANCE_PATH/role` ... seznam rolí a jejich XML definice  

## URL qserveru

`http://localhost:8180/fredhopper/query` ... zobrazování dotazů ve formě XML  
`http://localhost:8180/preview/` ... zobrazování dotazů ve formě HTML  
`http://localhost:8180/status/` ... zobrazení času spuštění qserveru  
`http://localhost:8180/fredhopper/up.txt` ... zobrazení času spuštění qserveru  
`http://localhost:8180/fredhopper/xml/index.jsp?fh_log=0`  
`http://localhost:8180/fredhopper-ws/services/FASWebService?wsdl` ... dotaz na qserver  
`http://localhost:8180/fredhopper` ... Fredhopper Business Manager – úprava konfigurace  
`http://localhost:20180/fredhopper/sysadmin/` ... System admin – provádění některých akcí na qserveru  
`wget -O - http://MA1FHORS01:8180/fredhopper/sysadmin/reload-config.jsp?select=business` ... znovu načte business.xml  

### Konfigurační soubory

`topology.txt` ... definice instancí pro vytvoření instalace pomocí cluster-config. Číslo instance určuje porty instance. např. instance 1 → 7180 + 1*1000, 10 → 7180 + 10*1000.  
`$FAS/conf/instance` ... číslo instance  
`$FAS/conf/instance.conf` ... config portů a dalších globálních proměnných JVM (memory, ...) – to samé pomocí DA: `deployment-agent-client describe-instance`  
`$FAS/conf/java.options*` ... JVM parametry procesu  
`$FAS/conf/enrich.py` ... config nastavení, které se budou respektovat během indexace  
`$FAS/conf/business.xml` ... business konfigurace pro qserver a indexaci  
`$FAS/conf/reporting-instance.conf` ... globální nastavení pro Pentaho Reporting (porty, memory, ...)  

### LOG soubory

`data/log/agent.log` ... log Deployment Agenta  
`data/instances/deployment/log/kitchen.log` ... log Deployment procesu (publikace konfigurace)  
`data/instances/etl/log/kitchen.log` ... log ETL procesu (indexace)  
`data/instances/<INSTANCE>/log/qserver.log` ... log JBoss AS – při spuštění qserveru  
`data/instances/<INSTANCE>/log/fredhopper.log` ... Fredhopper události v qserveru  
`data/instances/<INSTANCE>/log/xmlloader.log` ... logy XML loaderu  
`data/instances/<INSTANCE>/log/searchindexer.log` ... logy SearchIndexeru  
`data/instances/<INSTANCE>/log/treebuilder.<UNIVERSENAME>.log` ... logy Treebuilder procesu  
`data/instances/<INSTANCE>/log/syncserver.log` ... logy synchronizačního serveru (na STAGING)  
`data/instances/<INSTANCE>/log/syncclient.log` ... logy synchronizačního klienta (na LIVE)  
`~/data/instances/etl/log/kitchen.log`  
`~/data/log/agent.log` ... Deployment Agent log  
`~/data/instances/etl/log/pan.log` ... výstup transformace Data Manager (ETL – extract, transform, load)  
`~/data/instances/<INSTANCE>/log/*log` ... FAS logs instance  

## Příklady JMX objektů

`http://MA1FHORL01:8177/instance/LIVE1/process/searchindexer/monitor/mbeans.fredhopper.com:type=ItemStore/IndexingId`  
`/instance/<INSTANCE>/process/qserver/monitor/mbeans.fredhopper.com:type=ItemStore/ItemCount`  
`instance/<INSTANCE>/process/qserver/monitor/mbeans.fredhopper.com:type=QServer/DeploymentServerRole` (`bin/deployment-agent-client get-jmx SOUTH_LIVE1 qserver mbeans.fredhopper.com:type=QServer DeploymentServerRole`) ... vypíše, jakou roli běží qserver (staging/live)  
`/instance/<INSTANCE>/process/qserver/monitor/mbeans.fredhopper.com:type=ItemStore/ItemCount` ... celkový počet nahraných indexů  
`/instance/<INSTANCE>/process/qserver/monitor/mbeans.fredhopper.com:engine=<UNIVERSE>-<LOCALE>,server=Server,type=Search/Alive` ... vrátí "true", pokud je vyhledávání nastavené a dostupné pro danou kombinaci universe-locale.  
`/instance/<INSTANCE>/process/qserver/monitor/mbeans.fredhopper.com:type=Tree,universe=<UNIVERSE>/NavigationIndexSize` ... počet položek v Navigation Index pro specifický universe. Nejzajímavější k monitorování je počet položek v produktovém registru (universe).  
`/instance/<INSTANCE>/process/qserver/monitor/mbeans.fredhopper.com:engine=<UNIVERSE>-<LOCALE>,indextype=<INDEX>,server=Server,type=Search/Size` ... vrátí počet položek pro kombinaci universe-locale-index typ. Dostupné typy indexů jsou: "Index for spell correction suggestions", "Index over specific attributes of items", "Index over text content of items"  
`http://localhost:8177/instance/LIVE1/process/qserver/monitor/java.lang:name=ConcurrentMarkSweep,type=GarbageCollector/CollectionCount` ... ukáže počet Full GC od startu procesu  

## REPORTING

V FAS < 7 je součástí FAS reporting. Konkrétně Pentaho Reporting:

`bin/install` ... nainstaluje (přeinstaluje) parametry. Smaže Java nastavení a znovu vytvoří  
`$FAS/reporting/db` ... vzor Derby DB  
`$FAS/data/reporting/DB6` ... Derby DB – pro vyčištění reportingu je třeba smazat  
INFO: Inflating reporting/BACKUP.HISTORY  
INFO: Inflating reporting/service.properties  
INFO: Inflating reporting/log/log.ctrl  
INFO: Inflating reporting/log/logmirror.ctrl  
INFO: Inflating reporting/log/log180737.dat  
reporting/seg0/*  
Config: reporting-instance.conf: instanceX_reporting_qserver  (port např. 8180) (server.xml)  
Config - reporting-instance.conf: instanceX_reporting_jbossport (port např. 8280)  
(reporting-instance.conf - instance1_reporting_jbossport=8280 )  

URL:  
`http://localhost:8280/pentaho` ... přihlášení  
`http://localhost:8280/status/` ... status reportu
