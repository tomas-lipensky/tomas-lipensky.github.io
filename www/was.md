---
title: WebSphere Application Server
---

## Externí odkazy

[WAS - System requirements](http://www-01.ibm.com/support/docview.wss?uid=swg27006921)
[Dokumenty k WAS](ftp://ftp.software.ibm.com/software/webserver/appserv/library/)
`http://download.boulder.ibm.com/ibmdl/pub/software/websphere/wasce/updates/` ... update k WASCE
[Trial verze WebSphere Application Server](http://www.ibm.com/developerworks/downloads/ws/was/?S_TACT=105AGX28&S_CMP=TRIALS)
[Mnoho dokumentace k WAS](ftp://ftp.software.ibm.com/software/webserver/appserv/library/)
[IBM Support Assistant](http://www-01.ibm.com/support/docview.wss?uid=swg24020502) for WebSphere Application Server
AST ([L](http://www-01.ibm.com/support/docview.wss?uid=swg24014242),[W](http://www-01.ibm.com/support/docview.wss?uid=swg24014241)) - Application Server Toolkit ([L](ftp://public.dhe.ibm.com/software/websphere/appserv/support/tools/AST/local/refreshpacks/ast61/rp611/esd.image.ast.linux.zip), [W](ftp://public.dhe.ibm.com/software/websphere/appserv/support/tools/AST/local/refreshpacks/ast61/rp611/esd.image.ast.win32.zip))
[RAD](http://www.ibm.com/developerworks/downloads/r/rad/?S_TACT=105AGX23&S_CMP=DWNL) - IBM Rational Application Developer - Trial
[WebSphere Application Server Version 6.1 Information Center](http://publib.boulder.ibm.com/infocenter/wasinfo/v6r1/index.jsp?topic=/com.ibm.websphere.nd.doc/info/welcome_nd.html)
[Connection pooling](http://www-01.ibm.com/software/webservers/appserv/whitepapers/connection_pool.pdf)
[Redbook - Production Topologies for WebSphere Process Server and WebSphere ESB V6](http://www.redbooks.ibm.com/redbooks/pdfs/sg247413.pdf)
[IBM DevelopersWork](http://www.ibm.com/developerworks/views/websphere/libraryview.jsp) - Články k WebSphere
[Global WebSphere Community](http://www.websphereusergroup.org/)

## Interní odkazy

[WAS - troubleshooting](was-troubleshoot.html)

## Komponenty

WebSphere Stand alone - typ profilu, který hostuje aplikace a není spravován jiným procesem
Federated Application Server - (federovaný node) typ profilu, který hostuje aplikace a je spravován jiným profilem (procesem) - Konfigurační množina je celá (cell)
Deployment Manager - (dmgr) typ profilu, který nehostuje aplikace, ale spravuje všechny profily v cele
Node Agent - nehostuje aplikace, ale je prostředník mezi dmgr a federovanými nody
Administrative Agent, Job manager, Secure proxy server

## Instalace/odinstalace/aplikace oprav

Pro nalezení WebSphere Aplikačního Serveru (WAS) je užitečné vyjmenovat obvykle cesty k WAS součástem:

<dl>
`PLUGIN=/usr/WebSphere/Plugin|/opt/WebSphere/VERZE/Plugin` ... AIX|Linux WebSphere HTTP Plugin adresář
`WAS=/usr/IBM/WebSphere/AppServer|/usr/Websphere|/opt/IBM/WebSphere/AppServer|C:\program Files\IBM\WebSphere\AppServer` ... AIX|AIX|Linux|Win WebSphere AS adresář
`PROFILY=/usr/Websphere/profiles|/opt/IBM/Websphere/profiles` ... AIX|Linux WAS adresář s profily
`PROFIL=$PROFILY/PROFIL` ... adresář s profilem aplikačního serveru WAS
`UI=/opt/IBM/WebSphere/UpdateInstaller` ... adresář s Update Installerem
`WAS/wstemp` ... dočasná data administrační konzoly
</dl>

V případě nainstalovaných balíčků s WAS, lze hledat následující:

<dl>
`lslpp -l | grep WSBAA` ... WebSphere Base – aplikační server
`rpm -qa | grep WSIHS` ... WebSphere IBM HTTP Server
`lslpp -l | grep WSPAA` ... WebSphere Plugin – plugin WAS pro HTTP server
</dl>

### Architektura

Deployment Manager – DMgr – administrační centrální bod mnoha aplikačních serverů v administrační skupině – Cell – součást WAS ND edice (Network Deployment)  
Nodeagent – JVM, které dělá prostředníka mezi DMgr a jednotlivými servery – spouští, zastavuje, přenáší konfiguraci (synchronizuje)  
Aplikační servery – buď standalone – administruje se každý sám, nebo součástí Cellu – administrované pomocí DMgr  
[CIM](http://www.ibm.com/support/knowledgecenter/SSAW57_8.0.0/com.ibm.websphere.installation.nd.doc/info/ae/ae/tins_cim_overview.html) – Central Installation Manager – centrální místo na instalace, updaty a uninstalace AS  
[Job Manager](https://www.ibm.com/support/knowledgecenter/SS7K4U_8.5.5/com.ibm.websphere.nd.doc/ae/cagt_jobmanager.html) – administrační místo na posílání administračních úkolů pro AS registrovaných v administračních agentech ([admin agent](https://www.ibm.com/support/knowledgecenter/SS7K4U_8.5.5/com.ibm.websphere.nd.doc/ae/cagt_adminagent.html)) nebo DMgr. Popis v Redbooku [Flexible Management](http://www.redbooks.ibm.com/redpapers/pdfs/redp4839.pdf)  

### Instalace

`$PATH_TO_INSTALL_MEDIUM/WAS/install` ... instalace pomocí grafického průvodce  
`$PATH_TO_INSTALL_MEDIUM/WAS/install -options` [`response.txt`](response.txt) `-silent` ... tichá instalace bez grafiky  
`~/waslogs/*` ... logy z instalace – je třeba přepínač `traceLevel=INFO` pod UNIXem  
`C:\Documents and settings\Administrator\Local settings\Temp\niflogs` ... logy z instalace pod Win  
`$WAS/logs/install/log.txt` ... log instalace

#### Odinstalace

`$WAS/_uninst/uninstall -silent` ... odinstalace WASu

### Aplikace oprav, update

Spustit **IBM Update Installer** – průvodce instalací update-u pro WAS, IHS, ..:  
`$UI/update.sh` ... spustí UpdateInstaller průvodce  
`$WAS/bin/versionInfo.sh` ... verze WASu  
`$WAS/logs/update/$VERZE/updatelog.txt`

## Webové služby

`http://HOSTNAME:9060/admin` ... administrační konzola na Manažeru Distribuovaných serverů  
`https://HOSTNAME:9043/admin` ... administrační konzola na Manažeru Distribuovaných serverů – SSL  
`http://HOSTNAME:9060/ibm/console` ... administrační konzola na Standalone aplikačním serveru  
`http://localhost:9080/bpc` ... Portal WPC – WebSphere Process Serveru  
`http://localhost:9080/snoop` ... test interního HTTP transportu  
`http://localhost:9080/WSamples`  
`http://localhost:9080/PlantsByWebSphere`  
`https://localhost:9443/snoop` ... test SSL HTTPS transportu

## WAS: Start/Stop/Status

`$WAS/bin/*` ... binárky z tohoto adresáře spouští akce na výchozí (default) profil, pokud se nezadá jinak. Stejné binárky jsou v `$PROFIL/bin` a ty se spouští na daný profil  
`$PROFIL/bin/serverStatus -all` ... vypíše status všech serverů  
`$PROFIL/firststeps/firststeps.sh` ... první kroky po instalaci profilu v WAS – základní konfigurace profilu, start/stop  
`$PROFIL/bin/startNode.sh NODE` ... spustí node NODE v distribuovaném systému  
`$PROFIL/bin/startServer.sh AppServerN` ... spustí aplikační server AppServerN v profilu PROFIL  
`$PROFIL/bin/startManager.sh` ... spustí Deployment Manager  
`$PROFIL/bin/stopServer.sh` ... zastavení aplikačního serveru  
`$PROFIL/bin/stopNode.sh NODE` ... zastaví node NODE v distribuovaném systému  
`$PROFIL/bin/stopManager.sh` ... zastaví Deployment Manager  
`$IBMHTTP/bin/apachectl start` ... start IBM HTTP Serveru po startu WAS

## WAS: konfigurační binárky

`$WAS/bin/*` ... binárky z tohoto adresáře spouští akce na výchozí (default) profil, pokud se nezadá jinak. Stejné binárky jsou v `$PROFIL/bin` a ty se spouští na daný profil  
`$PROFIL/bin/ProfileCreator/pctPLATFORM` ... Profile Creation Wizard  
`$PROFIL/firststeps/firststeps.sh` ... grafický nástroj – první kroky po instalaci profilu v WAS – základní konfigurace profilu, start/stop, ivt, pmt, spuštění příkladů a admin konzoly, odkaz na infocentrum  
`$PROFIL/bin/migration.sh` ... Migration Wizard  
`$PROFIL/bin/ivt.sh` ... Installation Verification Test  
`$PROFIL/bin/ivt.sh server1 default -p 9081 -host myhost`  
`$PROFIL/bin/pmt.sh` ... Profile Management Tool – grafický nástroj na vytváření profilů

`$WAS/java/bin/java -cp ws_runtime.jar com.ibm.ws.security.util.PasswordEncoder secret` ... zakóduje heslo ve verzi 6.1  
`$WAS/java/bin/java -cp ws_runtime.jar com.ibm.ws.security.util.PasswordDecoder {xor}LDo8LTor` ... rozkóduje heslo ve verzi 6.1  
`$WAS/java/bin/java -cp securityimpl.jar:iwsorb.jar::ras.jar:wsexception.jar:bootstrap.jar:emf.jar:ffdc.jar com.ibm.ws.security.util.PasswordEncoder secret` ... zakóduje heslo secret ve verzi 6  
`$WAS/java/bin/java -cp securityimpl.jar:iwsorb.jar::ras.jar:wsexception.jar:bootstrap.jar:emf.jar:ffdc.jar com.ibm.ws.security.util.PasswordDecoder {xor}LDo8LTor` ... rozkóduje heslo {xor}LDo8LTor ve verzi 6  
`${WAS_HOME}/java/bin/java -Djava.ext.dirs=${WAS_HOME}/plugins:${WAS_HOME}/lib com.ibm.ws.security.util.PasswordDecoder {xor}JycnJycnJyc=` ... další možnost  
`$WAS/java/bin/java -cp securityimpl.jar:iwsorb.jar com.ibm.ws.security.util.PasswordEncoder secret` ... zakóduje heslo secret ve verzi 5  
`$WAS/java/bin/java -cp securityimpl.jar:iwsorb.jar com.ibm.ws.security.util.PasswordDecoder {xor}LDo8LTor` ... rozkóduje heslo {xor}LDo8LTor ve verzi 5  
`$WAS/bin/PropFilePasswordEncoder $PROFIL/properties/soap.client.props com.ibm.SOAP.loginPassword` ... zakóduje heslo v souboru s heslem pro wsadmin  
`$PROFIL/bin/addNode.sh DMGRSERVER DMGRPORT` ... federace nodu v profilu PROFIL k buňce (cell) spravované DMGR DMGRSERVER s SOAP portem DMGRPORT  
`$PROFIL/bin/removeNode.sh DMGRSERVER DMGRPORT` ... oddělení nodu v profilu PROFIL od buňky (cell) spravované DMGR  
`$PROFIL/bin/renameNode.sh DMGRSERVER DMGRPORT NOVEJMENO` ... přejmenování nodu v profilu PROFIL v buňce (cell) spravované DMGR na NOVEJMENO  
`$PROFIL/bin/syncNode.sh DMGRSERVER DMGRPORT` ... synchronizace nastavení **zastaveného** nodu v profilu PROFIL v buňce (cell) spravované DMGR podle konfigurace na DMGR  
`$PROFIL/bin/syncNode.sh DMGRSERVER DMGRPORT -stopservers -restart` ... automaticky zastaví servery, zesynchronizuje a nastartuje servery  
`$PROFIL/bin/backupConfig.sh` ... zazálohování profilu  
`$PROFIL/bin/restoreConfig.sh` ... obnovení profilu ze zálohy  
`$WAS/bin/manageprofiles.sh -help` ... správce profilu – vytváření/mazání/výpis/informace. Stejné přepínače jako u wasprofile + něco navíc  
`$WAS/bin/manageprofiles.sh -setDefaultName PROFIL` ... nastaví výchozí profil  
`$WAS/bin/manageprofiles.sh -backupProfile PROFIL` ... zazálohuje profil  
`$WAS/bin/manageprofiles.sh -restoreProfile PROFIL` ... obnoví profil ze zálohy  
`$WAS/bin/manageprofiles.sh -create -profileName AP1 -serverName AS1 -cellName TestCell -nodeName TestNode1`  
`$WAS/bin/ProfileManagement/pmt.sh` ... Profile Management Tool – průvodce vytvářením profilu  
`$WAS/bin/wasprofile.sh` ... správce profilu v nižších verzích než 6.0. Nahrazen příkazem `manageprofiles.sh`  
`$WAS/bin/wasprofile.sh -help` ... nápověda  
`$WAS/bin/wasprofile.sh -delete -help` ... nápověda k mazání profilu  
`$WAS/bin/wasprofile.sh -delete -profile PROFILE` ... smaže profil  
`$WAS/bin/wasprofile.sh -create -profileName PROFILE -profilePath PROFILEPATH -templatePath install_root/profileTemplates/default -nodeName NN -hostName HN -serverName SN` ... vytvoření profilu  
`$WAS/bin/wasprofile.sh -listProfiles` ... seznam profilů  
`$WAS/bin/wasprofile.sh -getName -profilePath PP` ... jméno profilu podle cesty  
`$WAS/bin/wasprofile.sh -getPath -profileName PROFILE` ... cesta profilu podle jména  
`$WAS/bin/wasprofile.sh -validateRegistry` ... otestování integrity registru profilu  
`$WAS/bin/wasprofile.sh -validateAndUpdateRegistry` ... otestování integrity registru profilu, smaže profily, které nelze najít  
`wsadmin -c "$AdminApp install /home/myDir/myApps/App1.ear {-appname appl1}"` ... pomocí [JACL](../jacl/) příkazu nainstaluje balíček s aplikací  
`wsadmin -lang jython -c "AdminApp.install('/home/myDir/myApps/App1.ear', '[-appname appl1]')"` ... pomocí [jythonu](../jython/) nainstaluje balíček s aplikací  
`wsadmin -f skript.jacl` ... spustí JACL skript  
`wsadmin -lang jython -f skript.py` ... spustí Jython skript  
`wsadmin -f test1.jacl -profile setup.jacl -conntype SOAP -port mymachinesoapportnumber -host mymachine` ... SOAP spojení na server mymachine a spustí JACL skript pod profilem nadefinovaným v setup.jacl  
`wsadmin -conntype NONE -c "$AdminApp uninstall app"` ... lokální uninstall aplikace  
`wsadmin -lang jython -conntype NONE -c "AdminApp.uninstall('app')"` ... lokální uninstall aplikace pomocí jythonu  
`$WAS\bin\WASService.exe` ... konfigurace WAS jako služby  
`$WAS\bin\WASService.exe -add "Deployment Mgr" -serverName dmgr -profilePath "C:\...\DmgrProfile1" -restart true` ... registrace služby  
`$WAS\bin\WASService.exe -remove` ... zrušení registrace služby  
[`ikeyman`](../sw/security.html) ... práce s SSL klíči  
[`gsk7cmd`](../sw/security.html) ... práce s SSL klíči  

## Logy

`$PROFIL/logs/dmgr/SystemOut.log` ... logy Deployment Manageru  
`$PROFIL/logs/nodeagent/SystemOut.log` ... logy Node Agenta (start/stop nodu)  
`$PROFIL/logs/nodeagent/stopServer.log` ... logy Node Agenta – zastavení nodu  
`$PROFIL/logs/nodeagent/startServer.log` ... logy Node Agenta – spuštění nodu  
`$PROFIL/logs/APPSERVER/SystemOut.log` ... logy aplikačního serveru APPSERVER  
`$PROFIL/logs/APPSERVER/stopServer.log` ... logy aplikačního serveru APPSERVER – zastavení serveru  
`$PROFIL/logs/APPSERVER/startServer.log` ... logy aplikačního serveru APPSERVER – spuštění serveru  
`install_root/logs/wasprofile/` ... logy příkazů wasprofile  
`$PROFIL/wstemp` ... session jednotlivých uživatelů přes webovou administrační konzolu  
`$PROFIL/log/AboutThisProfile.txt` ... informace o vytvořeném profilu (porty apod.)  
`??/commandAssistanceJythonCommands_USER.log` ... logy admin konzole  

## Konfigurační soubory

`$PROFIL/config/cells/$CELL/nodes/$NODE/serverindex.xml` ... porty  
`$PROFIL/config/cells/$CELL/virtualhosts.xml` ... porty  
`$PROFIL/config/cells/$CELL/security.xml` ... nastavení bezpečnosti, například bezpečný přístup k administrační konzoli apod.  
`$PROFIL/config/cells/FRELIXPRDAS1CCellAPAC/fileRegistry.xml` ... nastavení uživatelů  

## Sledování/ladění výkonu

PMI (Performance Monitoring Infrastructure) ... Monitoring and Tuning > Performance Monitoring Infrastructure (PMI)

## Služby, poskytovatelé služeb

### JMS

SIB (Service Integration Bus) je "doména zpráv" ve výchozím WebSphere AS. Na SIB se definují jednotliví členové SIBu – jednotlivé AS, ve kterých zpravidla bývá vytvořen Messaging Engine.  
1. `Application servers > server_name > SIB service > SIB_name > Configuration reload enabled` ... povolení aktivace některých změn bez restartu SIBu (aplikačních serverů, které jsou členy SIBu)  

### JDBC

[Oracle 10 JDBC](http://www.oracle.com/technetwork/database/enterprise-edition/jdbc-10201-088211.html) ovladače

#### Webový server a webové služby

Vytvoření Webového Serveru je potřeba k umožnění **generování konfiguračního** souboru k [WebSphere Pluginu](plugin.html). U IHS serveru s povolenou administrační konzolou umožňuje
 Webový server i **zastavení** a **spuštění** webového serveru, **propagaci konfiguračního souboru**, apod.

`Servers > Server Type > Webserver > New`  

Virtuální skupiny slouží k vytvoření tzv. skupin, které patří do stejného Virtuálního jména "Virtual Name". Obvykle 1 http server, nebo obecně 1 server s IP adresou hostuje několik
 domén – virtuálních jmenných adres. Do virtuální skupiny pak přiřazujeme jednotlivé aplikace, které jsou pod jednu virtuální jmennou adresou. V nastavení virtuální skupiny je třeba
 nastavit všechny porty, na kterých http server bude poslouchat a které následně bude přeposílat WebSphere Aplikačnímu Serveru

`Environment > Virtual hosts > default_host > Host Aliases > *:80`  

Aplikace, která bude k dispozici přes HTTP server se musí nastavit, aby byla HTTP serveru přístupná (skrz plugin). Není-li asociována k Webovému serveru, HTTP server nepoužívá pro URL
 plugin ale hledá stránku v adresáři se statickými stránkami definovaném v HTTP serveru (např. httpd.conf)

`Applications > WebSphere enterprise applications > APLIKACE > Manage Modules` ... označit webový modul web.xml a označit aplikační server i webový server, poté dát aplikovat a restartovat
 aplikaci. Následovně se vygeneruje a propaguje konfigurační soubor pluginu  

## Aplikace

Získání URL aplikace: HTTP konfigurační soubor + Plugin + application.xml a web.xml meta deskriptor aplikace  

`grep context-root $PROFIL/InstalledApps/*/*.ear/META-INF/application.xml` ... application.xml deskriptor aplikace  
`grep url-pattern $PROFIL/InstalledApps/*/*.ear/*.war/WEB-INF/web.xml` ... web.xml deskriptor aplikace

## wsadmin prostředí

wsadmin používá k administraci 5 základních příkazů: AdminControl, AdminConfig, AdminApp, AdminTask a Help  

`$WAS/web/mbeanDocs/index.html` ... popisy všech MBean typů

## shell: užitečné příkazy

`ps -ef | grep -v grep | grep WebS | awk '{ print $(NF-2),$(NF-1),$(NF) }' | sort | uniq`  
`ps -ef | grep httpd | grep -v grep | awk '{ print $9,$10,$11,$12,$13,$14 }' | sort | uniq`  
`LANG=en_US`
