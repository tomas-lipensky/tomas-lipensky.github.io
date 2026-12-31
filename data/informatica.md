---
title: Informatica
---

Starý nazev pro PowerCenter byl Power Mart. Proto zkratky pm.

## Externí odkazy

[Informatica network](https://network.informatica.com/community/informatica-network)  
[Informatica marketplace](https://marketplace.informatica.com/search-solr.jspa?facets=isservices:0;cid3:c-cat1;) - utility na stážení  
[Skripty k PowerCenter](https://marketplace.informatica.com/solutions/powercenter_useful_script_files)  
[End Of Life Matrix](https://network.informatica.com/message/106450)  
[Velocity - best practices](https://velocity.informatica.com/index.php/best-practices-all)  
[Informatica Marketplace](https://marketplace.informatica.com/index.jspa)  
[Informatica Network - Downloads](https://network.informatica.com/downloadsView.jspa)  

## Interní odkazy

[WAS](../www/was)  

## Architektura

Doména - je izolovaná administrativní jednotka. Může obsahovat mnoho nodů a služeb. Pro každou domenu je jedna Administrační konzole (Administrator tool)  
Node - ekvivalent pro server  
Service Manager - Gateway (Primary gateway) - Startuje a obsluhuje vsechny Informatica procesy na node, komunikuje s ostatnimi Service Managery, jeden SM je vždy hlavni, pusobi jako takzvany dispatcher nebo primary gateway  
Administrační konzola na portu 6008/6443 - tomcat catalina webova aplikace na administraci domény a služeb v domene  
Klienti - komunikují na portu 6007 s master gateway - Designer (pro vývojáře), Workflow manager, PowerCenter Workflow Monitor, Repository Manager  
Web Service Hub - port 7333 - služba na webovou integraci  
PowerCenter Workflow Manager ... klient na tvorbu a správu workflow  
PowerCenter Repository Manager  
PowerCenter Workflow Monitor  
PowerCenter Workflow Designer ... klient na tvorbu mappingu atd.  
Informatica Developer ... client for  Data Quality  
Administrator Tool - Web interface - administrcni konzole  
Mapping - transformace - reprezentace transformace v designeru  
session - implementace mappingu jako součást workflow managera - vyplnění detailů jako nazev souboru, cest atd.  
workflow - kompletní posloupnost tasks  
task - jednotlivé kroky workflow (session, command, email atd.)  
metadata - data about data, datamodel  
Configuration database ... konfigurace celé domény  
Repository ... informace o objektech PC a IPQ atd  
Repository database ... databáze ktera uchovává informace o objektech repozitáře  
Repository service ... služba ktera ma pristup k repository databazi a poskytuje informace o repozitari službám  
Folder ... složka v PowerCenter  
Project ... složka v IDQ  
PowerExchange ... solo produkt se solo klientem, data categorization, konektory k aplikacím jako MS Dynamics, SalesForce, AS400, atd.  
Proactive Monitoring - monitor operations in Informatica PowerCenter operations  
TDM - masking product  
Studio pro Data Transformation - B2B klient na import dat z PDF, word atd.  

## Služby

PowerCenter Integration Service ... motor PowerCentra, který spouští transformace  
PowerCenter Repository Service ... služba ktery  
Reporting Service - Reporting  
Data Inte S - IDQ - pmserver process  
Analyst Service ... IDQ služba, klient Informatica Analyst  
Model Repository Service ... IDQ služba zpřístupňující data v Repository DB IDQ službám  
Data Integration Service

## Instalace

Instalaci myslíme vždy instalací Service Managera + volba - vytvořit domenu, nebo přidat k domene

`http://localhost:6008/administrator` ... Administrační konzole  

## Prostředí

## Procesy, adresáře, konfiguracni soubory

isp/bin ... infacmd a infasetup + jar knihovny  
isp/logs ... logy domény  
java/jre/bin java  
server/bin ... cmd utility  
server/infa_shared ... PC app soubory + app logy  
tomcat/bin ... startup/stop skripty  
tomcat/logs ... logy Tomcatu  

## Start/stop

$INFHOME/tomcat/bin/infaservice.sh startup  
$INFHOME/tomcat/bin/infaservice.sh shutdown  

## Konfigurace

$INFA_HOME/domains.infa ... konfigurace domény  

### Logy

C:\Informatica\9.6.0\server\infa_shared\SessLogs ... logy jobů (sessions)  

## Procesy - komponenty

## Příkazy

infacmd  
infasetup  
pmpasswd HESLO ... zakryptuje heslo HESLO. V příkazové řádce lze pouzit pouze zakryptované heslo  
pmcmd  
pmrep help  
$INFA_HOME/server/bin/pmrep connect -d DOMAIN -r RS -n user -X PWC_PASS ... připojení k repozitáře RS v domene DOMAIN uživatelem USER s kryptovaným heslem uloženým v proměnné PWC_PASS  
$INFA_HOME/server/bin/pmrep objectimport -i SOUBOR.xml -c CONTROL_file  
[pmp massupdate](https://marketplace.informatica.com/mpresources/docs/Userguide_2075.pdf) ... hromadný update, používá jako vstup výstup z ExecuteQuery  
pmrep backup -o outputdirectory\outputfile –f ... záloha  
pmrep cleanup ... odpojení z repozitáře, smaže pmrep.cnx  
./tools/debugtools/infaDump/infa9dump.sh
cat $INFHOME/version.txt ... ukáže verzi  
export INFA_DEFAULT_DOMAIN_PASSWORD=dfasdff23r23= ... zakryptované heslo pro infacmd.sh  
infacmd.sh ping -dn DOMAIN ... zjistí zda jede domena DOMAIN  
infacmd.sh ping -dn DOMAIN -nn NODE ... zjistí zda jede node NODE  
infacmd.sh isp ListServices -dn DOMAIN ... vylistuje sluzby v domene DOMAIN  
infacmd.sh listPlugins ... vylistuje pluginy  
bind27 VASDB ... zkouška ODBC spojeni, seznam nadefinovaných spojeni v ODBC.ini  

## monitoring

## Struktura DB

SELECT A.SUBJ_NAME AS FOLDER_NAME FROM OPB_SUBJECT A ORDER BY 1 ... seznam složek  

## Best practice

## Zaloha

- binární - adresáře s instalací
- Infra_shared ... adresář se běhovými info
- všechny data databazi

## Databáze

### Configuration DB

Databáze

### Repository DB

MX ... náhledy (views) na objekty PowerCentra - workflows atd.  

## Otázky

Otázky  
Informatica Support - information about environment - how to synchronize, reason\\-
