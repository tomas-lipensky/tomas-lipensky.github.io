---
title: "[WebSphere Application Server](was.html) - jython"
---

## Externí odkazy

$WAS/web/mbeanDocs/index.html ... Popisy všech MBean typů  

[WebSphere Application Server Administration Using Jython](http://my.safaribooksonline.com/book/web-development/websphere/9780137043699) - kniha na Safari Books Online  

## Interní odkazy

[WAS](was.html)  
[Python](../dev/python.html)  
[JACL](jacl.html)  

## wsadmin

wsadmin používá k administraci 5 základních příkazů: AdminControl, AdminConfig, AdminApp, AdminTask a Help  

### AdminControl

AdminControl.completeObjectName('type=DeploymentManager,node=NODE1') ... vypíše první objekt, který odpovídá zadání  
AdminControl.getCell() ... vrátí jméno cely  
AdminControl.getNode() ... jméno node  
AdminControl.queryNames('*') ... vypíše všechny objektové jména MBeanů jedoucích v MBean serveru  
AdminControl.queryNames('WebSphere:type=Server,node=NODE1,*') ... provede filtraci. "WebSphere:" je nepovinný údaj  
AdminControl.queryNames('type=ApplicationManager,cell='+AdminControl.getCell()+',*') ... další příklad filtrace  
print AdminControl.invoke(MBean,'getVersionsForAllProducts') ... provede operaci (akci) getVersionsForAllProducts a vypíše výstup  
AdminControl.invoke(AdminControl.queryName('type=ApplicationManager,node=NODE,*'), 'stopApplication', APPNAME) ... zastaví aplikaci APPNAME  
AdminControl.invoke(AdminControl.completeObjectName('type=NodeSync,node=SICNODE01,*'),'sync') ... synchronizace nodu  
AdminControl.getAttribute(AdminControl.completeObjectName('type=Server,node=NODE1,*'),'pid') ... přečte hodnotu atributu pid v MBeanu, který jsme vyhledali completeObjectName  
Grafický tool: [MBeanInspector](http://www.alphaworks.ibm.com/tech/mbeaninspector)(MBI) se doporučuje používat z Admin konzoly na všechny JMX MBeany. Nedodává se k WAS6, funguje ten z WAS5  
AdminControl.setAttribute() ... nastavování atributů  
AdminControl.stopServer(SERVER_NAME, NODE_NAME) ... zastaví server na node  

#### AdminConfig

print AdminConfig.types() ... seznam všech TYPŮ objektů (konfiguračních typů)  
print AdminConfig.attributes('ApplicationServer') ... seznam a popis atributů u jednotlivých položek (z AdminConfig.types)  
print AdminConfig.parents('ApplicationServer') ... Vypíše otcovský konfigurační typ pro konfigurační typ ApplicationServer  
AdminConfig.getid('/Node:AS03TDMGR01/Server:dmgr/') ... vrátí ID (Konfigurační jméno) pro objekt, (formát: "viditelné jméno(konfigurační soubor a položka)"). Lomítka / oddělují jednotlivé konfigurační typy od druhých, = odděluje typ od hodnoty  
AdminConfig.getid('/JDBCProvider:AAA/') ... vrátí ID všech nalezených objektů (jako AdminConfig.list, ale s vyhledáváním podle klíče)  
AdminConfig.list(TYP) ... seznam objektů daného typu (seznam všech TYPŮ: AdminConfig.types)  
print AdminConfig.list('ApplicationServer') ... vrátí seznam ID objektů konfiguračního typu ApplicationServer - seznam Aplikačních serverů  
print AdminConfig.list('JDBCProvider') ... seznam JDBC poskytovatelů - jejich ID  
print AdminConfig.list('Cell') ... Ukáže ID cely  
print AdminConfig.list('ClusterServer') ... Ukáže ID cely  
print AdminConfig.list('Node') ... Ukáže ID nodu  
print AdminConfig.list('VirtualHost') ... seznam Virtual hostů  
print AdminConfig.list('WebModuleDeployment') ... seznam Web modulů  
print AdminConfig.defaults('ApplicationServer') ... Vypíše výchozí hodnoty pro daný konfigurační typ  
print AdminConfig.show('ODGEMB/nodes/AS03TDMGR01/servedmgr(cells/PREPRrs/dmgr|server.xml#Server_1)') ... Ukáže nastavení (atributy) parametrů daného objektu (lze jej získat pomoci AdminConfig.getid)  
print AdminConfig.showall('dmgr(cells/PREPRODGEMB/nodes/AS03TDMGR01/servers/dmgr|server.xml#Server_1)') ... Ukáže nastavení (atributy) parametrů daného objektu (ID) (lze jej získat pomoci AdminConfig.getid, nebo AdminConfig.list)  
print AdminConfig.showAttribute(AdminConfig.getid('/Node:AS03TDMGR01/Server:dmgr/')), 'name') ... Ukáže pouze parametr (atribut) name daného objektu  
print AdminConfig.showAttribute(ID, 'name') ... Ukáže parametr name u ID  
AdminConfig.modify() ... modifikace parametrů ( [ ['promenna1', 'hodnota1'], ['promenna2', 'hodnota2']]  
AdminConfig.modify(gAdminConfig.getid('/JDBCProvider:AAA/'), ['description', "Popis"]('description', "Popis")) ... příklad změny popisu, přepínače u objektu jako 'description' můžete vidět pomoci AdminConfig.show  
AdminConfig.create('VirtualHost',CELL_OBJECT,['name','vhost_name']('name','vhost_name'))) ... vytvoření parametrů  
AdminConfig.remove('SERVER_CONFIG_ID') ... odstranění aplikačního serveru  
AdminConfig.save() ... uloží změny udělané ve wsadminu  
AdminConfig.reset() ... zruší změny udělané ve wsadminu  

#### AdminApp

print AdminApp.help() ... seznam funkcí AdminApp  
AdminApp.isAppReady("JMENO_APLIKACE") ... true, když aplikace je ready (je jí možné spustit)  
print AdminApp.list() ... vylistuje nainstalované aplikace  
print AdminApp.listModules() ... vylistuje nainstalované moduly aplikací  
print AdminApp.listModules('TradeApplication') ... Vylistuje moduly jedné aplikace  
print AdminApp.options('WS_BIEN') ... ukáže přepínače aplikace WS_BIEN  
AdminApp.installInteractive('C:/PROGRA~1/IBM/WebSphere/AppServer/installableApps/ivtApp.ear') ... instalace aplikace  
AdminApp.install('c:/tmp/appl.ear', ["server", "serv2"], ["-appname", "IVT app"]("server", "serv2"], ["-appname", "IVT app") ') ... instalace aplikace, poté AdminConfig.save  
AdminApp.install('c:/tmp/appl.ear', ['server', 'serv2', '-node', 'NODE', '-cluster', 'CLUSTER', '-appname', 'IVT app') ... instalace aplikace  
AdminApp.install('/opt/delivery/BLMONITOR/blm1.1-rc6.ear', '[ -nopreCompileJSPs -distributeApp -nouseMetaDataFromBinary -nodeployejb -appname BLMONITOR_1.1-rc6 -createMBeansForResources -noreloadEnabled -nodeployws -validateinstall warn -noprocessEmbeddedConfig -filepermission .*\.dll=755#.*\.so=755#.*\.a=755#.*\.sl=755 -noallowDispatchRemoteInclude -noallowServiceRemoteInclude -MapResRefToEJB [ "BLM Web Application" "" blmwapp.war,WEB-INF/web.xml jdbc/netdb javax.sql.DataSource jdbc/netdb10 "" "" ]( "BLM Web Application" "" blmwapp.war,WEB-INF/web.xml jdbc/netdb javax.sql.DataSource jdbc/netdb10 "" "" ) -MapModulesToServers [ "BLM Web Application" blmwapp.war,WEB-INF/web.xml WebSphere:cell=SICCELL,node=SICNODE01,server=as_blmonitor+WebSphere:cell=SICCELL,node=SICNODE01,server=ihs_sic ]( "BLM Web Application" blmwapp.war,WEB-INF/web.xml WebSphere/cell=SICCELL,node=SICNODE01,server=as_blmonitor+WebSphere/cell=SICCELL,node=SICNODE01,server=ihs_sic ) -MapWebModToVH [ "BLM Web Application" blmwapp.war,WEB-INF/web.xml blmonitor_vh ]( "BLM Web Application" blmwapp.war,WEB-INF/web.xml blmonitor_vh )]' )  
AdminApp.install('c:/tmp/appl.ear', [ -nopreCompileJSPs -distributeApp -nodeployejb -appname ' + newAppName + ' -createMBeansForResources -noreloadEnabled -nodeployws -validateinstall off -noprocessEmbeddedConfig -MapWebModToVH [.* .*.war,.* ' + VirtualHostName + ' ](.* .*.war,.* ' + VirtualHostName + ' ) -MapModulesToServers [.* .*.war,.* ' + SERVERS_MAPPING + ' ](.* .*.war,.* ' + SERVERS_MAPPING + ' ) -MapResRefToEJB [.* "" .*.war,.* ' + JDBC_Resource_Ref + ' javax.sql.DataSource ' + JDBC_JNDI_Name + ' ](.* "" .*.war,.* ' + JDBC_Resource_Ref + ' javax.sql.DataSource ' + JDBC_JNDI_Name + ' )] )  
print AdminApp.options('LOKACE_EAR') ... ukáže přepínače aplikace v lokaci  
AdminApp.uninstall('IVT App') ... odinstalace aplikace  
AdminApp.editInteractive('IVM app') ... interaktivní editace aplikace  
AdminApp.edit("IVT App", ["MapModulesToServers", ["IVT Application", "ivt_appr.war,WEB-INF/web.xml", "WebSphere:cell=CEL,node=NODE,server=SERVER,cluster=CLUSTER]("IVT Application", "ivt_appr.war,WEB-INF/web.xml", "WebSphere/cell=CEL,node=NODE,server=SERVER,cluster=CLUSTER)] ) ... editace app rezervu, poté AdminConfig.save  

#### AdminTask

print AdminTask.help('-commandGroups') ... Seznam všech skupin administrativních úkolů  
print AdminTask.help('ClusterConfigCommands') ... Informace o skupině administrativních úkolů ClusterConfigCommands  
print AdminTask.help('createCluster') ... informace o administrativním úkolu createCluster  
print AdminTask.help('-commands') ... seznam všech příkazů a jejich stručný popis  
AdminTask.createCluster('-interactive') ... Interaktivní vyplňování parametrů v úkolu createCluster  
AdminTask.createApplicationServer('-interactive') ... Interaktivní vytvoření aplikačního serveru  
AdminTask.deleteServer('-interactive') ... Interaktivní smazání aplikačního serveru  
AdminTask.listNodes() ... seznam Nodu  
AdminTask.listServerTypes() ... seznam typů serveru  
AdminTask.showServerInfo(ID_applikacniho_serveru) ... ukáže informace o appl. serveru  

#### Help

print Help.AdminControl() ... vypíše příkazy v balíku AdminControl  
print Help.AdminControl('completeObjectName') .... popíše příkaz AdminControl.completeObjectName  
print Help.attributes(AdminControl.completeObjectName('type=Server,node=NODE1,*')) ... vypíše atributy daného MBeanu  

## shell: užitečné příklady

ps -ef | grep -v grep | grep WebS | awk '{ print $(NF-2),$(NF-1),$(NF) }' | sort | uniq  
ps -ef | grep httpd | grep -v grep | awk '{ print $9,$10,$11,$12,$13,$14 }' | sort | uniq  
LANG=en_US

## wsadmin: příklady administrace

Seznam aplikací, jiný způsob:

```py
print AdminControl.queryNames('type=Application,*')
```

Seznam aplikací a modulů:

```py
for ap in AdminApp.list().split():
        for mo in AdminApp.listModules(ap).split():
                print ap + " : " + mo
```

Seznam aplikací a jejich přiřazení:

```py
for ap in AdminApp.list().split():
        for aaa in AdminApp.view(ap,['-MapWebModToVH','-MapModulesToServers']).split('\n'):
                if aaa.rfind('Serveur:') > -1:
                        print ap + " - " + aaa[10:-1]
```

Seznam aplikací a přiřazení k serverům:

```py
for ap in AdminApp.list().split():
        for mo in AdminApp.listModules(ap).split():
                for aaa in AdminApp.view(mo,['-MapWebModToVH','-MapModulesToServers']).split('\n'):
                        if aaa.rfind('Serveur:') > -1:
                                print mo + " - " + aaa[10:-1]
```

Zastavení Deployment Managera:

```py
AdminControl.stopServer('dmgr','NODE')
```

nebo

```py
AdminControl.invoke(AdminControl.completeObjectName('type=Server,processType=DeploymentManager,*'),'stop')
```

Zastavení Node agenta:

```py
AdminControl.stopServer('nodeagent','NODE')
```

nebo

```py
AdminControl.invoke(AdminControl.completeObjectName('type=Server,node=NODE,name=nodeagent,*'),'stop')
```

Start Aplikačního serveru:

```py
AdminControl.startServer('server2','NODE')
```

nebo

```py
AdminControl.invoke(AdminControl.completeObjectName('type=Server,node=NODE,name=NODE,*'),'launchProcess', 'server2')
```

nebo

```py
AdminControl.invoke(AdminControl.queryNames('*:*,node=NODE',launchProcess', 'server2')
```

Zastavení Aplikačního serveru:

```py
AdminControl.stopServer('server2','NODE')
```

zastavení všech Ap. serverů na jednom node: [stopApsOnNode.py](stopApsOnNode.py)  

Reset DMGR k replikaci manuálních změn v XML na všechny nody:

```py
wsadmin DMGR> set config [$AdminControl queryNames *:*,type=ConfigRepository,process=dmgr]
wsadmin DMGR> $AdminControl invoke $config refreshRepositoryEpoch
```

Reset NODE k přepsání manuálních změn v XML na NODE konfiguraci z DMGRy:

```py
wsadmin NODE> set config [$AdminControl queryNames *:*,type=ConfigRepository,process=nodeagent]
wsadmin NODE> $AdminControl invoke $config refreshRepositoryEpoch
```

wsadmin -f [timeout.py](timeout.py) ... nastavení timeout v Administrativní konzoli  
wsadmin -f [showMBeans.py](showMBeans.py) ... vypíše běžící MBeans  

Seznam aplikací, které běží:

```py
AdminControl.queryNames('type=Application, node=NODE,*')
```

Status všech aplikací: [StatusOfApps.py](StatusOfApps.py)  

Start zastavených aplikací:

```py
AdminControl.invoke(AdminControl.queryNames('type=AplicationManager,node=NODE,process=server1,*'),'startApplication','APLIKACE')
```

Stop aplikace:

```py
AdminApp.list() ... najdi aplikaci
print AdminControl.queryNames('type=Application,name=APLIKACE,*') ... najdi aplikační server
AdminControl.invoke(AdminControl.queryNames('type=ApplicationManager,process=SERVER,*),'stopApplication','APLIKACE')
```

Start clusteru:

```python
print AdminControl.queryNames('type=Cluster,*')
AdminControl.invoke(AdminControl.completeObjectName('type=Cluster,name=CLUSTER1,*'),'start')
```

Zastavení clusteru:

```python
print AdminControl.queryNames('type=Cluster,*')
AdminControl.invoke(AdminControl.completeObjectName('type=Cluster,name=CLUSTER1,*'),'stop')
```

Vygenerování konfigurace Web-pluginu:

```python
pluginGen = AdminControl.completeObjectName('type=PluginCfgGenerator,*')
AdminControl.invoke(pluginGen,'generate',"C:/PROGRA~1/IBM/WebSphere/AppServer/profiles/Dmgr01/config CELL CELLMANAGER dmgr plugin-cfg.xml")
```

Zapnutí logování WebSphere komponent:

```py
print AdminControl.queryNames('type=TraceService,*')
ts=AdminControl.completeObjectName('type=TraceService,process=serve1,*')
AdminControl.setAttribute(ts,'traceSpecification','com.ibm.ejs.*=all')
```

Vypnutí zapínání aplikace při startu aplikačního serveru: [DisableAppl.py](DisableAppl.py)  

Listování Virtual Hostů:

```py
wsadmin>print AdminConfig.list('VirtualHost')
admin_host(cells/TestCell|virtualhosts.xml#VirtualHost_2)
default_host(cells/TestCell|virtualhosts.xml#VirtualHost_1)
wsadmin>print AdminConfig.show('admin_host(cells/TestCell|virtualhosts.xml#VirtualHost_2)')
wsadmin>print AdminConfig.show('admin_host(cells/TestCell|virtualhosts.xml#VirtualHost_2)')
[aliases [(cells/TestCell|virtualhosts.xml#HostAlias_4) (cells/TestCell|virtualhosts.xml#HostAlias_5)]]
[mimeTypes [(cells/TestCell|virtualhosts.xml#MimeEntry_101) (cells/TestCell|virtualhosts.xml#MimeEntry_102) (cells/TestCell|virtualhosts.xml#MimeEntry_103) (cells/TestCell|virtualhosts.xml#MimeEntry_104) (cells/TestCell|virtualhosts.xml#MimeEntry_105) (cells/TestCell|virtualhosts.xml#MimeEntry_106) (cells/TestCell|virtualhosts.xml#MimeEntry_107) (cells/TestCell|virtualhosts.xml#MimeEntry_108) ....
wsadmin>print AdminConfig.show('admin_host(cells/TestCell|virtualhosts.xml#HostAlias_4)')
[hostname *]
[port 9060]
wsadmin>print AdminConfig.show('admin_host(cells/TestCell|virtualhosts.xml#HostAlias_5)')
[hostname *]
[port 9043]
```

počet spojení do DB, vyčištění fronty spojení:

```python
ds=AdminControl.queryNames('*:type=DataSource,process=as_espacejobs_1,name=calbdsnp033_refonte,*')
print AdminControl.invoke(ds, 'showPoolContents')
print AdminControl.invoke(ds, "showAllPoolContents")
AdminControl.invoke(ds, "purgePoolContents", "immediate")
```

Start všech Listenerů na messaging

```python
for lPort in AdminControl.queryNames('type=ListenerPort,*').split():
  state = AdminControl.getAttribute(lPort, 'started')
  print(lPort, "    ", state)
  if state == 'false':
    AdminControl.invoke(lPort, 'start')
```

programek od Pavla k listování URL k aplikacím: [list_app_mod_vh_alias.jy](list_app_mod_vh_alias.jy)
