---
title: IBM Infosphere - Datastage
---

## Odkazy

[IIS - dokumentace](http://www-01.ibm.com/support/docview.wss?uid=swg27041358#qs)  
[IIS system requirements](http://www-01.ibm.com/support/docview.wss?uid=swg27036191)  
[Datastage training](https://www.ibm.com/datastage/training)  
[IBM Education manager - Monitoring memory consumption of datastage process](http://publib.boulder.ibm.com/infocenter/ieduasst/imv1r0/index.jsp?topic=/com.ibm.iea.infosphere_is/infosphere_is/8.5/ProbDeter/MemoryUsage/player.html)  
[IBM Education manager - Datastage](http://publib.boulder.ibm.com/infocenter/ieduasst/imv1r0/index.jsp?topic=/com.ibm.iea.datastage/plugin_coverpage.html)  
[InfoSphere DataStage](https://www-947.ibm.com/support/entry/myportal/product/information_management/infosphere_datastage?productContext=-2069227258) – stránka podpory  
[IBM InfoSphere Information Server, system requirements](http://www-01.ibm.com/support/docview.wss?uid=swg21315971)  
[Datastage tutorial](http://etl-tools.info/en/datastage/datastage_tutorial.htm)  

## Komponenty

Datastage (Infosphere Information Server) se skládá z několika komponent:

- Designer – windows program na vytváření ETL jobů
- Director – windows program na spouštění a kontrolu jobů
- Administrator – windows program na administraci DS (projekty, uživatelé atd.)
- Manager – windows program na prohlížení a editaci DS repozitáře (tabulek, jobů, transformací, ...)

## Procesy, adresáře, konfigurační soubory

Pěkný popis Datastage [procesů](https://dstagenotes.wordpress.com/tag/dsrpcd/)

`dsrpcd` ... DSRPC Service – Datastage RPC (Remote Procedure Call) – součást DS Engine – umožňuje DS klientům připojit se k DS engine  
`ps -ef | grep dscs` ... počet připojených klientů (proces adfdscs)  
`ps -ef | grep dsapi_slave` ... počet klientů přistupujících k repozitáři (proces dsapi_slave)  
`ps -ef | grep "JobMonApp"` ... proces, který zachytává výkonnostní statistiky  
`ps -ef | egrep -e "phantom|osh"` ... zrovna jedoucí ETL úlohy  
`com.ibm.iis.common.wlm.service.server.ds.DSWLMServer` ... IBM Information Server WorkLoad Management (WLM) Server  
`com.ibm.datastage.runtime.odbqapp.server.ODBQueryAppSocketServer`  
[com.ibm.datastage.runtime.engmonapp.EngMonApp](https://www.ibm.com/support/knowledgecenter/SSZJPZ_11.5.0/com.ibm.swg.im.iis.ds.monitor.doc/topics/intro.html)  
`com.ascential.acs.logging.agent.LoggingAgentSocketImpl` ... Logging agent – loguje události do metadata repozitáře  
`com.ibm.datastage.runtime.resmonapp.ResMonApp`  
`ResourceTracker`  
`DSAppWatcherStart` / `DSAppWatcher.exe` ... App Watcher Service  
`RunAgent` / `ASBAgent` – (Unix/Win) předává požadavky Služební vrstvy (service layer) do InfoSphere Information serveru  
`tl_dsservice` ... DSTELNET windows služba umožňující připojení telnetem  
`dsservice.exe` ... DataStage Engine Resource Service služba  

## Start/stop/status/info

``DS=`cat /.dshome` `` ... instalační cesta instance (popřípadě `.dshome2`)  
`. $DS/dsenv` ... inicializace prostředí  
`$DS/bin/uv -admin -stop` ... stop DS služeb (Engine) (DSEngine, uvrpc daemon, JobMonApp, resource_tracker)  
`$DS/bin/uv -admin -start` ... start DS služeb  
`$DS/bin/uv -admin -info` ... informace o instanci (verze, lokace, status)  
`$DS/../ASBNode/bin/NodeAgents.sh stop` ... zastaví ASB agenty  
`$DS/../ASBNode/bin/NodeAgents.sh start` ... spustí ASB agenty  
`cat $DS/.dsrel` ... verze IIS Datastage  
`$DS/Version.xml` ... verze IIS Datastage  
`ipcs|grep adf` ... sdílená paměť Datastage  
`netstat -a|grep dsrpc` ... síťový tok datastage  
`$DS/../DSODB/bin/DSAppWatcher.sh -status` ... status služeb, které sbírají data (AppWatcher, EngMonApp, ODBQueryApp, ResMonApp)  
`$DS/../DSODB/bin/DSAppWatcher.sh -start EngMonApp` ... start EngMonApp  
`$DS/Server/PXEngine/java/jobmoninit -stop` ... zastaví JobMonApp resource_tracker  
`$DS/Server/PXEngine/bin/shutdown_trackers [-local | -configFile $CONFIG_FILE]` ... zastaví jen resource_tracker  

## URL

`http://IP:port/ibm/iis/launchpad/` ... rozcestník pro konzole  
`http://IP:port/ibm/iis/console/` ... Web Administration console pro IIS  
`http://IP:port/ibm/iis/dc/console/` ... Operations console pro IIS  
`http://IP:port/ibm/imam/console/main/main.jsp` ... Metadata Asset Manager  
`http://IP:port/ibm/iis/qs/StandardizationRulesDesigner` ... Standardization Rules Designer  
`http://IP:port/` ... Web console pro Datastage verze 8 a níž  
`http://IP:port/RegistrationServlet/registration` ... Java naming space informace  

## Konfigurace

`$DS/../../ASBNode/bin/DirectoryCommand.sh` ... práce s adresářem uživatelů a skupin – vyžaduje autentifikaci  
`$DS/../../ASBNode/bin/DirectoryCommand.sh -usr isadmin -pwd isadmin -list USERS` ... seznam uživatelů  
`$DS/../../ASBServer/bin/DirectoryAdmin.sh -user -userid dsadmin -password HESLOo01` ... přidá nového uživatele  
`$DS/../../ASBServer/bin/DirectoryAdmin.sh -user -s -idp * -max_count 200` ... seznam uživatelů  
`$DS/../Configurations/`  
`$DS/../DSEngine/uvconfig` ... obecné parametry DS  
`$DS/../../Clients/istools/cli/`[`istool`](http://www-01.ibm.com/support/knowledgecenter/SSZJPZ_11.3.0/com.ibm.swg.im.iis.iisinfsv.assetint.doc/topics/commandset.html) `ODBAdmin countdb -domain server:port -server server -username dsadm -password dspwd -upto 15 -days -verbose`  
`$DS/../DSEngine/bin/uvregen` ... vygeneruje binární uvconfig  
`$DS/../DSEngine/dsenv` ... proměnné prostředí  
`$DS/uvodbc.config` , `$PROJECT/uvodbc.config` ... konfigurace ODBC spojení a driverů  
`DataStageJobExecutor.properties` ... připojovací parametry TWS plug-inu pro DS pro kontroly jobů  
`/dspx_moteur_pr/IBM/InformationServer/Server/Configurations/default.apt` ... konfigurace projektu  
`Server/DSODB/DSODBConfig.cfg` ... konfigurace pro kolektory dat (AppWatcher, EngMonApp, ODBQueryApp, ResMonApp)  
`$DS/../PXEngine/etc/restrack_settings` ... konfigurace logu resource trackeru  

## Logy

`$DS/../DSWLM/logs/wlm.properties`  
`grep submitJob wlm.*.log` ... vypíše, kdy se nastartoval jaký job  
[Logging agent](http://www-01.ibm.com/support/docview.wss?uid=swg21439251)  

## Příkazy

`$DS/ASBNode/bin/SessionAdmin.sh -url https://server_hostname:server_port -user username -password plaintext_password -kill-user-sessions` ... ukončí neadministrátorské připojení  
`$DS/ASBNode/bin/SessionAdmin -url https://server_hostname:server_port -user username -password plaintext_password -set-maint-mode ON` ... zapne maintenance mode – zakáže připojovat neadministrátorským účtům  
`$DS/ASBNode/bin/SessionAdmin -url https://server_hostname:server_port -user username -password plaintext_password -set-maint-mode OFF` ... vypne maintenance mode – zakáže připojovat neadministrátorským účtům  
`$DS/bin/dssh` ... `uvsh` ... Universe Shell – Administrator Command Prompt – příkazový interface, který umožní přístup k objektům – historie běhu jobů, datasource, ...  
`$DS/bin/dssh; LOGTO project_name; DS_CONNECT; DS_CONNECT dsn` ... připojení do projektu, vylistování datasourceů, připojení k datasourcu  
`$DS/bin/dsadmin -listprojects` ... seznam projektů  
`$DS/bin/dsadmin -listenv PROJ1` ... seznam parametrů projektu PROJ1 (APT_CONFIG_FILE je konfigurace a lokace adresáře s projektem)  
`$DS/bin/dsadmin -listproperties PROJ1` ... další parametry projektu  
`$DS/bin/dsjob -lprojects` ... seznam projektů  
`$DS/bin/dsjob -ljobs PROJEKT` ... seznam jobů v projektu  
`$DS/bin/dsjob -jobinfo PROJEKT JOB` ... informace o jobu  
`$DS/bin/dsjob -logsum PROJEKT JOB` ... summary událostí – který job kdy jak jel  
`$DS/bin/dsjob -report PROJEKT JOB` ... podrobný report  
`$DS/bin/`[`dsjob -run`](https://www.ibm.com/support/knowledgecenter/en/SSZJPZ_8.5.0/com.ibm.swg.im.iis.ds.cliapi.ref.doc/topics/r_dsvjbref_Starting_a_Job.html) `PROJECT JOB` ... spustí job  
Returncody jobu: 0 RUNNING, 1 RUN OK, 2 RUN with WARNINGS, 3 RUN FAILED, 96 UNKNOWN, 97 STOPPED, 98 NOT RUNNABLE  
`export APT_CONFIG_FILE=/dspx_moteur_pr/IBM/InformationServer/Server/Configurations/default.apt` ... potřeba pro orchadmin  
`$DS/../PXEngine/bin/orchadmin` ... práce s Filesety a datasety  
`$DS/../PXEngine/bin/orchadmin diskinfo -a` ... ukáže info o discích  
`$DS/../PXEngine/bin/orchadmin check`  
`DSXImportService -List –DSXFile c:\archives\oldproject.dsx` ... vylistuje obsah DSX souboru  

## Příkazy DS clienta

`dscmdimport.exe /H=myfrvmmop1datap /U=domain\user /P=heslo /NUA projekt a.dsx /V` ... přenos dsx souboru  
`dscc /h server /u domena/uzivatel /p heslo PROJEKT /j JOB`  
`dssearch -domain DATASTAGEDES:9080 -user wasadmin -password wasadmin -server DATASTAGEDES -ljobs -matches Transformacion *`  

## Databáze

- XMETA – x metadata DB – Datastage metadata
- DSODB – Operations database
- IADB – Information Analysis DB – Information Analyzer modul – hledá sloupce, které jsou vhodné na primární klíče a jiné
- QSDB – Qualitystage DB – Qualitystage modul

## Procesy

`com.ibm.iis.common.wlm.service.server.ds.DSWLMServer`  
`com.ascential.acs.logging.agent.LoggingAgentSocketImpl`  
`com.ibm.datastage.runtime.resmonapp.ResMonApp` ... Resource monitor – monitoruje systémové zdroje (CPU, paměť, ...) a zaznamenává je do DSODB. ResMonApp používá ResTrackApp proces na jednotlivých nodech.  
`JobMonApp` ... job monitor – poskytuje informace o jobu pro Datastage Director  
`com.ibm.datastage.runtime.engmonapp.EngMonApp` ... engine monitor – DS Engine ukládá události do Events adresáře. EngMonApp posílá data do DSODB a maže soubory  
`com.ibm.datastage.runtime.odbqapp.server.ODBQueryAppSocketServer` ... Komunikuje s DSODB a předává data ASBAgentovi pro Operations Console a pro `istool ODBAdmin`  
`dsrpcd` ... Engine – rodičovský proces jobů – spouští joby (transformace)  
`ASBNode/bin/RunAgent` ... Node agent – interface mezi WAS a metadata serverem  
`Server/PXEngine/DSResourceTracker/bin/ResTrackApp` ... Resource tracker – sledovač zdrojů (CPU, paměti atd. pro lepší správu a pro Operations console) – je potřeba pro ResMonApp, který posílá data do DSODB  
`GP1P02IDSP02Node02Cell GP1P02IDSP02Node02 server1`  
`com.ibm.iis.common.wlm.service.server.ds.DSWLMServer` ... WorkLoad Manager Server – spouští v Enginu joby (transformace) na základě pravidel (max. počet souběžných procesů, priorit atd.)  
`DSResourceTracker`  
`resource_tracker`  
`DSAppWatcherStart`  
`com.ascential.acs.logging.agent.LoggingAgentSocketImpl`  

## Utility, nástroje

ISA – nástroj na získávání informací o IIS, exporty se posílají na software support – PMR  

### uvsh - dssh

`LOGTO projekt;` ... připojení k projektu  
`SELECT * FROM DS_JOBS;` ... seznam IDček všech jobů  
`SELECT JOBNO FROM DS_JOBS WHERE NAME LIKE '%<JOB NAME>%'` ... zjistí JOBID  
`SELECT CATEGORY FROM DS_JOBS WHERE NAME = '$job'` ... cesta (adresář) k jobu  
`SELECT TIMESTAMP FROM RT_LOG123;` ... seznam časů všech událostí pro jobID 123  
`SELECT TYPE,TIMESTAMP,FULL.TEXT FROM RT_LOGnnn`  
`SELECT @ID,TYPE,WAVE.NO,TIMESTAMP,MSG.ARGS,MSG.TEXT,FULL.TEXT,SEVERITY FROM RT_LOG974`  
`SELECT * FROM DS_AUDIT;` ... Audit  
`CLEAR.FILE RT_LOG$JOBNO;` ... vyčistí data o běhu jobů – umí i "Clear" utilita v Directoru  
`LIST DS_JOBS WITH JOBNO=14` ... ukáže, co je za job JOBID 14 (data v `$PROJECTDIR/RT_CONFIG$JOBID`)  
`SELECT PATH FROM UV_SCHEMA` ... seznam cest k jednotlivým projektům  

## Datastage databáze

`db2 connect to xmeta`  
`select * from` [`DSODB.JOBRUN`](https://www.ibm.com/support/knowledgecenter/en/SSZJPZ_11.5.0/com.ibm.swg.im.iis.ds.monitor.ref.doc/topics/jobruntable.html) `fetch first 10 rows` ... seznam úloh z Workload managera z DSODB  
[SELECT H.HostName](https://www.ibm.com/support/knowledgecenter/SSZJPZ_11.5.0/com.ibm.swg.im.iis.ds.monitor.doc/topics/queryodb.html), J.ProjectName, J.JobName, R.InvocationId, S.MajorStatusName, R.RunStartTimeStamp  
FROM DSODB.JobExec AS J, DSODB.JobRun AS R, DSODB.Host AS H, DSODB.RunMajorStatusRef AS S  
WHERE  H.HOSTID = J.HOSTID AND  R.JOBID = J.JOBID AND  R.RunMajorStatus = S.MajorStatusCode  
AND  R.RunStartTimeStamp >= '2011-09-26' ORDER BY R.RunStartTimeStamp;
