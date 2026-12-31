---
title: MDM CS - Colaborative Server (PIM, CE)
---

## Externí odkazy

[Product information](http://www-01.ibm.com/software/data/master-data-management/) - on IBM sites  
[MDM Developers](https://www.ibm.com/developerworks/community/blogs/64033fdd-4a35-4733-852f-a39abcdf4fb3/?lang=en) - on IBM DevelopersWorks  
[MDM training](http://www-304.ibm.com/services/learning/ites.wss/us/en?pageType=page&c=a0000038)  
[MDM 10.1 documentation](http://pic.dhe.ibm.com/infocenter/mdm/v10r1/index.jsp) on IBM InfoCenter  
konkurence - [Informatica MDM](http://www.informatica.com/us/products/master-data-management/mdm/)  
[Seznam MDM CS shell skriptu](http://www-01.ibm.com/support/knowledgecenter/SSWSR9_11.0.0/com.ibm.pim.ssc.doc/scripts/pim_ref_scriptcontainer.html)  
[DW - Install cluster environment](http://www.ibm.com/developerworks/data/library/techarticle/dm-1402mdmcoll1/)  
[DW - MDMCS Java API Extensions](http://www.ibm.com/developerworks/data/library/techarticle/dm-1312mdmjapi/index.html)  

### Interní odkazy

[WAS](../www/was)  
[Python](../dev/python.html)  
[JACL](../www/jacl)  

## MDM portfolio

## URL aplikace

`http://IP:7507/` ... MDM aplikace  
`https://IP:9043/ibm/console/` ... WAS administrační konzole  

## [Procesy](http://www-01.ibm.com/support/knowledgecenter/SSWSR9_11.4.0/com.ibm.pim.ins.doc/pim_con_pim_components.html?cp=SSWSR9_11.4.0%2F1-2-1-2), adresáře, konfigurační soubory

`admin` ... startuje a zastavuje služby na vzdálených počítačích  
`eventprocessor` ... dispatchuje události mezi jednotlivými komponentami  
`workflowengine` ... zpracovává události z workflow a na základě toho mění data v databázi  
`scheduler` ... provozuje všechny naplánované úkoly. Komunikuje s aplikací skrz DB, filesystem a rmiregistry  
`queuemanager` ... posílá dokumenty z MDM CS  
`appsvr` ... Aplikační server - webové prostředí  
`rmiregistry` ... registr dostupných služeb, jejich funkcí a připojovacích metod k nim  

## Start/stop

**Kompletní stop MDM**
`su - -c "/opt/IBM/HTTPServer/bin/apachectl -k stop"` ... stop IHS  
`$TOP/go/stop_local.sh` ... stop MDM  
`/opt/IBM/WebSphere/profiles/Dmgr01/bin/stopManager.sh` ... stop WAS DMGR  
`/opt/IBM/WebSphere/profiles/AppSrv01/bin/stopNode.sh` ... stop WAS NODEAGENT  
`su - db2inst1 -c "db2stop"` ... stop databáze  

**Kompletní start MDM**
`db2start` ... start DB2  
`/opt/IBM/WebSphere/profiles/Dmgr01/bin/startManager.sh` ... start WAS DMGR  
`/opt/IBM/WebSphere/profiles/AppSrv01/bin/startNode.sh` ... start WAS NODEAGENT  
`$TOP/bin/go/start_local.sh` ... start MDM  
`su - -c "/opt/IBM/HTTPServer/bin/apachectl -k start"` ... start IHS  

**Ovládání jednotlivých komponent**
`$TOP/bin/go/svc_control.sh --action=start  --svc_name=scheduler_WPCVM` ... nastartuje pouze scheduler  

**Status**
`$TOP/bin/test_db.sh` ... test připojení do DB  
`$TOP/bin/go/rmi_status.sh` ... seznam všech služeb a jejich status  
`$TOP/bin/go/get_service_status.sh --svc_name scheduler_LINUX01` ... status komponenty (služby)  
`$TOP/bin/get_ccd_version.sh` ... zobrazí verzi MDM CS  

### Konfigurace

`$TOP/bin/conf/env_settings_ini` ... základní soubor konfigurace  
`$TOP/setup.sh` ... první konfigurace prostředí (cesty ke konfiguraci env_settings and $TOP) + test prostředí (php knihovny, syntaxe env_settings_ini)  
`$TOP/bin/configureEnv.sh` ... generování konfiguračních souborů (xml, atd.). Přepíše všechny konf. soubory kromě common.properties  
`$TOP/etc/default/common.properties` ... hlavní nastavení MDM. Není přepsáno configureEnv.sh, jen aktualizováno. Není real-time, je třeba restartovat službu  
`$TOP/etc/default/log.xml` ... konfigurace logu MDM - změna je real-time, není třeba restartovat JVM  
`$TOP/etc/default/data_entry_properties` ... konfigurace IHM (WAS aplikace), měnění položek portálu - přidávání nových menu a JARů. Není online, potřeba restart WAS  
`$TOP/etc/default/db.xml` ... obsahuje data na připojení DB  
`$TOP/etc/default/mdm_cache.properties` ... cache parametry pro objekty  
`$TOP/bin/conf/service_mem_settings.ini` ... nastavení velikosti paměti JVM  
[`docstore_mount.xml`](http://www-01.ibm.com/support/docview.wss?uid=swg1JR41393) ... nastavení montování adresářů do docstore  

### Logy

Pokud není urceno jinak, tak jsou logy v $TOP/log, v adresářích ${komponentya}_${instance} a v User_Logs.

`default.log` ... události komponenty  
`db.log` ... pomalé requesty (20 minut), ne pro jednotlivé DB query  
`svc.pid` ... pid procesu  
`svc.out` ... informace ze startu služby (classpath, jaké služby komponenty jsou spuštěny atd)  
`svc.err`, `exception.log` ... chyby  

## Procesy - komponenty

`rmi_LINUX01` ... RMI Registry – ELF proces, který dělá directory services pro MDM CS  
`admin_LINUX01` ... `java com.ibm.ccd.admin.common.Admin`  
`eventprocessor_LINUX01` ... `java com.ibm.ccd.common.event.EventProcessor`  
`workflowengine_LINUX01` ... `java com.ibm.ccd.workflow.common.WorkflowEngine`  
`queuemanager_LINUX01` ... `java com.ibm.ccd.connectivity.common.QueueService`  
`appsvr_LINUX01` ... WAS  
`scheduler_LINUX01` ... `java com.ibm.ccd.scheduler.common.Scheduler`  

## Monitoring

`bin/go/rmi_status.sh` (`perl /elixas/IBM/MDMPIM/bin/perllib/rmiStatus.pl`) který spustí java třídu com.ibm.ccd.admin.common.RootAdmin na URL `trigo_url=http://HOST:7514` není
vhodný na monitoring - když nejede MDM, dlouhý timeout, když j... ukáže všechny procesy, neupozorní, když nějaké procesy chybí. Lze zkombinovat s jiným skriptem který obhospodaří jiné podmínky (existence RMI portu, timeout, počet procesů).
Stejně to nepokryje větsinu případů, kdy proces existuje, ale není funkční.

Efektivní je monitorovat existenci procesu WAS, httpd, rmiregistry, admin eventprocessor workflowengine scheduler queuemanager

log monitoring SystemOutLog na všechny exception.log a SystemOut.log

URL monitoring

## Best practice

- Nesestavovat Master Data z často měnících se položek - cena atd.

## Struktura DB

Vsechna data se importuji fo tabulky ITA, ulozene sloupce ID (id polozky) a BLOB - serializovana data (specialni format obsahujici všechny mozne atributy) ktere nejsou citelna z DB, ale pomoci API (napr. trida getItemId(attr1="red"). Pomale na operace, optimalizovane na extenzivni atributy a misto.v DB. Tabulky ITM jsou interni idexace produktu podle atributu, interni indexace definovana jen v MDM.
Od MDM9 nelze hledat nezindexovana data. Zavadi se ttabulka s XML. Pro kazdy pridany produkt se data updatuji v ITA, pokud se parametry indexuji, tak se updatuje ITM (idnex) a navic se produkt v XLM forme prida do XLM tabulky, kde probiha hledani v pripade nezindexovanych atributu.
Hledani podle atributu probiha tak, ze se nejdriv vyraz provede na zindexovanych sloupcich - predfiltrovana data, a zbytek se hleda v XML tabulce.
Kazda zmena parametru je verzovana. Zmena se prida jako dalsi polozka do ITA, updatuje se verze starte polozky a prida se do indexu nova verze. Cisteni lze dělat.jen smazanim starych verzi.

## DocStore

Úložiště dokumentů, nachází se jak v DB tak i na disku $TOP/public_html/suppliers. Pokud je soubor na disku, musí být vytvořena reference v DB. Stará se o to "služba" docstore_mount (docstore_mount.xml je konfigurace). "Collaboration Manager - Document store"

## Repports

Jedna se o joby. Joby jsou buď "import", "export", nebo "report". Reporty jsou joby ktere jsou buď napsány MDM skriptovacím jazyku (forma vbs), pripona .script, nebo skripty napsané v shelu nebo perlu na disku. "Product Manager - Repports"

## Záloha

Binární - adresáře s instalací (MDM, WAS) - před každým updatem, deployem. DB - všechna data v MDM, včetně DocStore. Je možno dělat studený i teplý backup. Je potřeba i zálohovat exporty/importy z/do SAP a být opatrný s restorem aby se neztratila data z importu/exportu

## Scheduler

Je proces, který čte v DB co má dělat. Admin proces zapíše do DB udělej report1 s parametry1 a scheduler čte každých x min/sek tabulku a najde report1 parametry1 co má vykonat a vykoná to.

## Monitoring

užití tablespaces, disku na DB, disku, procesu, URL, kontrola zpracování importu/exportu

## Údržba

Mazání logů, DocSto.e. $TOP/src/db/schema/util/oracle/purge_profiles.sh - trace při profilování (debugu), $TOP/src/db/schema/util/drop_temp_agg_tables.pl, $TOP/src/db/schema/util/drop_log_tables_seq.pl, $TOP/src/db/schema/util/oracle/delete_versions_before_date.pl, $TOP/bin/db/analyze_schema.sh

### Ovládání pomocí JAVA_RT

`. $TOP/bin/compat.sh` ... načte proměnné, mimo jiné JAVA_RT  
`$JAVA_RT com.ibm.ccd.common.wpcsupport.util.SupportUtil --cmd=getRunTimeCacheDetails` ... ukáže využití cache  
`$JAVA_RT com.ibm.ccd.common.wpcsupport.util.SupportUtil --cmd=getRunTimeMemDetails` ... ukáže využití paměti  
$JAVA_RT com.ibm.ccd.common.wpcsupport.util.SupportUtil --cmd=filterLogFiles  --fromtime="${_CCD_FROMTIME}"  --totime="${_CCD_TOTIME}" --srcDir="${WORKDIR}
/pimLogs"  
$JAVA_RT com.ibm.ccd.common.wpcsupport.util.SupportUtil --cmd=getTimeStamp  
$JAVA_RT com.ibm.ccd.common.wpcsupport.util.SupportUtil --cmd=validateAdmin  
$JAVA_RT com.ibm.ccd.common.wpcsupport.util.SupportUtil --cmd=validateServc --svclist=all  

## Vývoj

[DW: InfoSphere MDM Collaboration Server V10.0 design strategy and implementation, Part 1: A guideline using a sample business case](http://www.ibm.com/developerworks/data/library/techarticle/dm-1207designstrategy/index.html?ca=drs-)  
[DW: MDMCS design strategy and implementation](http://www.ibm.com/developerworks/data/library/techarticle/dm-1304designstrategy2/index.html) - Nastavení IDE, konvence, přístupy, best practice atd.  

### MDM Skripty

#### Export lookup table

```java
var envObjList = new EnvObjectList();
envObjList.addAllObjectsToExport("LOOKUP_TABLE_CONTENT");
var result = exportEnv(envObjList, "LOOKUP_CONTENT_export_20140918_153200.zip");
out.println("result: " + result);
```

#### Export current “JOB_LOOKUP_EXPORT_” Tables content

```java
var envObjList = new EnvObjectList();

envObjList.setTypeToExport("LOOKUP_TABLE");
envObjList.addObjectByNameToExport("JOB_LOOKUP_EXPORT_BPG", null, "CREATE_OR_UPDATE");
envObjList.addObjectByNameToExport("JOB_LOOKUP_EXPORT_ELIXCORE", null, "CREATE_OR_UPDATE");
envObjList.addObjectByNameToExport("JOB_LOOKUP_EXPORT_ELIXPUBLISH", null, "CREATE_OR_UPDATE");
envObjList.addObjectByNameToExport("JOB_LOOKUP_EXPORT_ELIXSPEC", null, "CREATE_OR_UPDATE");
envObjList.addObjectByNameToExport("JOB_LOOKUP_EXPORT_OGCOM", null, "CREATE_OR_UPDATE");
envObjList.addObjectByNameToExport("JOB_LOOKUP_EXPORT_OGDIM", null, "CREATE_OR_UPDATE");
envObjList.addObjectByNameToExport("JOB_LOOKUP_EXPORT_SAPTR", null, "CREATE_OR_UPDATE");

envObjList.setTypeToExport("LOOKUP_TABLE_CONTENT");
envObjList.addObjectByNameToExport("JOB_LOOKUP_EXPORT_BPG", null, "CREATE_OR_UPDATE");
envObjList.addObjectByNameToExport("JOB_LOOKUP_EXPORT_ELIXCORE", null, "CREATE_OR_UPDATE");
envObjList.addObjectByNameToExport("JOB_LOOKUP_EXPORT_ELIXPUBLISH", null, "CREATE_OR_UPDATE");
envObjList.addObjectByNameToExport("JOB_LOOKUP_EXPORT_ELIXSPEC", null, "CREATE_OR_UPDATE");
envObjList.addObjectByNameToExport("JOB_LOOKUP_EXPORT_OGCOM", null, "CREATE_OR_UPDATE");
envObjList.addObjectByNameToExport("JOB_LOOKUP_EXPORT_OGDIM", null, "CREATE_OR_UPDATE");
envObjList.addObjectByNameToExport("JOB_LOOKUP_EXPORT_SAPTR", null, "CREATE_OR_UPDATE");

var result = exportEnv(envObjList, "JOB_LOOKUP_CONTENT_export.zip");
out.println("result: " + result);
```

#### Vymazání BUSINESS RULES

```java
var ctgName = "BUSINESS_RULES";

var time1 = today().getTime();

var i = 0;
var item;
forEachCtgItem(ctgName, item) {
  out.writeln("Delete item " + item.getCtgItemPrimaryKey());
  deleteCtgItem(item);
  i++;
}
out.writeln("Deleted items : " + i);

var time2 = today().getTime();
var delay = time2 - time1;
out.writeln("Time : " + delay + " seconds");
```

### Databáze

`TSEC_SCU_USER` ... seznam uživatelů
