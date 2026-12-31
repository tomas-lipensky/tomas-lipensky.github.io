---
title: MDM CS - Collaborative Server (PIM, CE)
---

## Externí odkazy

[Product information](http://www-01.ibm.com/software/data/master-data-management/) - on IBM sites  
[MDM Developers](https://www.ibm.com/developerworks/community/blogs/64033fdd-4a35-4733-852f-a39abcdf4fb3/?lang=en) - on IBM DevelopersWorks  
[MDM training](http://www-304.ibm.com/services/learning/ites.wss/us/en?pageType=page&c=a0000038)  
[MDM 10.1 documentation](http://pic.dhe.ibm.com/infocenter/mdm/v10r1/index.jsp) on IBM InfoCenter  
konkurence - [Informatica MDM](http://www.informatica.com/us/products/master-data-management/mdm/)  

## Interní odkazy

[WAS](was.html)  
[Python](../dev/python.html)  
[JACL](jacl.html)  

## MDM portfolio

## URL aplikace

`http://IP:7507/` ... MDM aplikace  
`https://IP:9043/ibm/console/` ... WAS administrační konzole  

## Procesy, adresáře, konfigurační soubory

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
`$TOP/bin/go/svc_control.sh --action=start --svc_name=scheduler_WPCVM` ... nastartuje pouze scheduler

**Status**  
`$TOP/bin/test_db.sh` ... test připojení do DB  
`$TOP/bin/go/rmi_status.sh` ... seznam všech služeb a jejich status  
`$TOP/bin/go/get_service_status.sh --svc_name scheduler_LINUX01` ... status komponenty (služby)  
`$TOP/bin/get_ccd_version.sh` ... zobrazí verzi MDM CS  

## Konfigurace

`$TOP/bin/conf/env_settings_ini` ... základní soubor konfigurace  
`$TOP/setup.sh` ... první konfigurace prostředí (cesty ke konfiguraci env_settings a $TOP) + test prostředí (PHP knihovny, syntaxe env_settings_ini)
`$TOP/bin/configureEnv.sh` ... generování konfiguračních souborů (XML, atd.). Přepíše všechny konf. soubory kromě common.properties
`$TOP/etc/default/common.properties` ... hlavní nastavení MDM. Není přepsáno `configureEnv.sh`, jen aktualizováno. Není v reálném čase, je třeba restartovat službu
`$TOP/etc/default/log.xml` ... konfigurace logů MDM - změna je v reálném čase, není třeba restartovat JVM
`$TOP/etc/default/data_entry_properties` ... konfigurace IHM (WAS aplikace), měnění položek portálu - přidávání nových menu a JARů. Není online, potřeba restart WAS
`$TOP/etc/default/db.xml` ... obsahuje data na připojení DB
`$TOP/etc/default/mdm_cache.properties` ... parametry cache pro objekty

## Logy

Pokud není určeno jinak, tak jsou logy v $TOP/log, v adresářích ${komponenta}_${instance} a v User_Logs.

`default.log` ... události komponenty  
`db.log` ... pomalé requesty (20 minut), ne pro jednotlivé DB query  
`svc.pid` ... PID procesu  
`svc.out` ... informace ze startu služby (classpath, jaké služby komponenty jsou spuštěny atd.)  
`svc.err`, `exception.log` ... chyby

## Procesy - komponenty

`rmi_LINUX01` ... RMI Registry – ELF process, který dělá directory services pro MDM CS  
`admin_LINUX01` ... `java com.ibm.ccd.admin.common.Admin`  
`eventprocessor_LINUX01` ... `java com.ibm.ccd.common.event.EventProcessor`  
`workflowengine_LINUX01` ... `java com.ibm.ccd.workflow.common.WorkflowEngine`  
`queuemanager_LINUX01` ... `java com.ibm.ccd.connectivity.common.QueueService`  
`appsvr_LINUX01` ... WAS  
`scheduler_LINUX01` ... `java com.ibm.ccd.scheduler.common.Scheduler`

## monitoring

`bin/go/rmi_status.sh` (`perl /elixas/IBM/MDMPIM/bin/perllib/rmiStatus.pl`) který spustí java třídu com.ibm.ccd.admin.common.RootAdmin na URL `trigo_url=http://FRELIXPRDAS1A.loreal.wans:7514` není
vhodný na monitoring - když nejede MDM, dlouhý timeout, když jede ukáže všechny procesy, neupozorní, když nějaké procesy chybí. Lze zkombinovat s jiným skriptem který obhospodaří jiné podmínky (existence RMI portu, timeout, počet procesů).
Stejně to nepokryje většinu případů, kdy process existuje, ale není funkční.

Efektivní je monitorovat existenci procesu WAS, httpd, rmiregistry, admin eventprocessor  workflowengine scheduler queuemanager

log monitor SystemOutLog na všechny exception.log a SystemOut.log

URL monitoring

## Best practice

- Nesestavovat Master Data z často se měnících položek - cena atd.

## Struktura DB

Všechna data se importují do tabulky ITA, uložené sloupce ID (id položky) a BLOB – serializovaná data (speciální formát obsahující všechny možné atributy), která nejsou čitelná z DB, ale pomocí API (např. třída getItemId(attr1="red")). Pomalé na operace, optimalizované na extenzivní atributy a místo v DB. Tabulky ITM jsou interní indexace produktů podle atributů, interní indexace definovaná jen v MDM.
Od MDM9 nelze hledat neindexovaná data. Zavádí se tabulka s XML. Pro každý přidaný produkt se data aktualizují v ITA, pokud se parametry indexují, tak se aktualizuje ITM (index) a navíc se produkt v XML formě přidá do XML tabulky, kde probíhá hledání v případě neindexovaných atributů.
Hledání podle atributu probíhá tak, že se nejdřív výraz provede na indexovaných sloupcích - predfiltovaná data, a zbytek se hledá v XML tabulce.
Každá změna parametru je verzována. Změna se přidá jako další položka do ITA, aktualizuje se verze staré položky a přidá se do indexu nová verze. Čištění lze dělat jen smazáním starých verzí.

## DocStore

Úložiště dokumentů, nachází se jak v DB tak i na disku $TOP/public_html/suppliers. Pokud je soubor na disku, musí být vytvořena reference v DB. Stará se o to „služba" docstore_mount (docstore_mount.xml je konfigurace). „Collaboration Manager - Document store"

## Reporty

Jedná se o joby. Joby jsou buď „import", „export" nebo „report". Reporty jsou joby, které jsou buď napsány MDM skriptovacím jazykem (forma VBS), přípona .script, nebo skripty napsané v shellu nebo Perlu na disku. „Product Manager - Reports"

## Záloha

Binární - adresáře s instalací (MDM, WAS) - před každým updatem, deployem. DB - všechna data v MDM, včetně DocStore. Je možné dělat studený i teplý backup. Je potřeba i zálohovat exporty/importy z/do SAP a být opatrný s restorem, aby se neztratila data z importu/exportu

## Scheduler

Je proces, který čte v DB, co má dělat. Admin proces zapíše do DB „udělej report1 s parametry1" a scheduler čte každých x min/sek tabulku a najde report1 parametry1, co má vykonat a vykoná to.

## Monitorování

Využití tablespaces, disku na DB, disku, procesů, URL, kontrola zpracování importu/exportu

## Údržba

Mazání logů, DocStore, $TOP/src/db/schema/util/oracle/purge_profiles.sh - trace při profilování (debugu), $TOP/src/db/schema/util/drop_temp_agg_tables.pl, $TOP/src/db/schema/util/drop_log_tables_seq.pl, $TOP/src/db/schema/util/oracle/delete_versions_before_date.pl, $TOP/bin/db/analyze_schema.sh

## Ovládání pomocí JAVA_RT

`. $TOP/bin/compat.sh` ... načte proměnné, mimo jiné `JAVA_RT`  
`$JAVA_RT com.ibm.ccd.common.wpcsupport.util.SupportUtil --cmd=getRunTimeCacheDetails` ... ukáže využití cache  
`$JAVA_RT com.ibm.ccd.common.wpcsupport.util.SupportUtil --cmd=getRunTimeMemDetails` ... ukáže využití paměti  
`$JAVA_RT com.ibm.ccd.common.wpcsupport.util.SupportUtil --cmd=filterLogFiles --fromtime="${_CCD_FROMTIME}" --totime="${_CCD_TOTIME}" --srcDir="${WORKDIR}/pimLogs"`  
`$JAVA_RT com.ibm.ccd.common.wpcsupport.util.SupportUtil --cmd=getTimeStamp`  
`$JAVA_RT com.ibm.ccd.common.wpcsupport.util.SupportUtil --cmd=validateAdmin`  
`$JAVA_RT com.ibm.ccd.common.wpcsupport.util.SupportUtil --cmd=validateServc --svclist=all`

## MDM Skripty

### Export lookup table

```java
var envObjList = new EnvObjectList();
envObjList.addAllObjectsToExport("LOOKUP_TABLE_CONTENT");
var result = exportEnv(envObjList, "LOOKUP_CONTENT_export_20140918_153200.zip");
out.println("result: " + result);
```

### Export current “JOB_LOOKUP_EXPORT_” Tables content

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

### Vymazání BUSINESS RULES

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
