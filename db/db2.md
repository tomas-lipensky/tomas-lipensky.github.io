---
title: IBM DB2
---

## Odkazy

[Historie na linuxsoft](http://www.linuxsoft.cz/article.php?id_article=1684)  
[DB2 články](http://www.databasejournal.com/features/db2/) na databasejournal.com  
[IBM DB2 Express-C](http://www.db2teamblog.com/2010/11/rpm-and-deb-packages-for-db2-express-c.html) - volná verze DB2  
[Instalace DB2 klienta](http://newpush.com/installing-the-db2-95-client-on-aix-61/)  
[DW - Nativní DB2 enkrypce](https://www.ibm.com/developerworks/community/groups/service/html/communityview?communityUuid=fc834388-7630-4b28-9abd-2f6e702b7df7#fullpageWidgetId=Wde943098055e_4dce_8377_a82fbb3a7d55&file=a39bb3eb-5ea5-4c43-a0da-48e3eef294ed)  
[DW - DB2 security - 4: Authorities and privileges](http://www.ibm.com/developerworks/data/library/techarticle/dm-0601wasserman/index.html)  
[DW - DB2 security - 8: Best practice](http://www.ibm.com/developerworks/data/library/techarticle/dm-0607wasserman/index.html)  
[DW - DB2 security - 11: security plugin](http://www.ibm.com/developerworks/data/library/techarticle/dm-0802kligerman/)  
[GSS Pluginy](http://www.ibm.com/developerworks/data/library/techarticle/dm-0512patil/) - vysvětlení na IBM DW  
[DW - DB2 security](http://www.ibm.com/developerworks/views/data/libraryview.jsp?search_by=db2%20security%20series) - celý seriál  
[DW - nastavení SSL komunikace](http://www.ibm.com/developerworks/data/library/techarticle/dm-1306securesocketlayers/index.html)  
[Education assistant](http://www-01.ibm.com/support/knowledgecenter/websphere_iea/home_iea.dita)  
[DW - Everything You Wanted to Know About DB2 Universal Database Processes](http://www.ibm.com/developerworks/data/library/techarticle/0304chong/0304chong.html)  
[Recommended AIX Virtual Memory Manager settings for DB2 database product](http://www-01.ibm.com/support/docview.wss?uid=swg21328602)  

## Komponenty

DAS ... database administration service - služba, která umožňuje vzdálenou a centrální administraci databází  
Instalace ... nainstalované binárky, které pak používají jednotlivé instance  
Instance ... vlastník databází, procesů, souborů  
Databáze ... soubor nastavení, tablespace, tabulek, dat a práv  

## Instalace

`instance/db2ls` ... seznam instancí  
`install/db2_deinstall -a` ... odinstalace  
`db2licm -x` ... znovu ověří licenční informace  
`db2licm -g /tmp/db2licence.txt` ... report o licenci  
`db2licm -l` ... informace o licenci  

## Instance

## Práce s instancemi

`db2cmd -i -w db2clpsetcp` ... iniciace proměnných ve Windows, aby bylo možné spouštět DB2 příkazy  
`db2greg -g -dump` ... vypíše DB2 registry (seznam instancí, cesta k instanci atd.)  
`$DB2DIR/bin/db2greg -delservrec service=DB2,version=9.7.0.10,installpath=/usr/IBM/db2/v9.7` ... vymaže instanci  
`$DB2DIR/instance/db2icrt -s client InstName` ... vytvoření instance (v tomto případě klienta)  
`db2ilist` ... seznam všech instancí  
`db2iauto -on db2test` ... nastaví automatické spuštění instance po restartu  
`db2idrop instance` ... smaže instanci (musí existovat konfigurační soubory v sqllib)  
`db2iset` ... nastavení instancí  
`db2iupdt INST1` ... update (zvýšení FP) nebo přesunování instance mezi instalacemi  
`db2iupgrade INST1` ... upgrade DB2 instance na instalaci, ze které se spouští db2iupgrade  
`db2mtrk -i -d -a` ... Memory Track - využití paměti DB2 instancí  
`db2top -m $WAITTIME -b $1 -o ${DIR}/db2top-${2}.csv` ... ukládá statistiky db2 instance do csv  
`db2fmcd` ... DB2 Fault Monitoring components  
`db2support c:\windows\temp -o collect-db2support` ... shromažďování dat pro IBM podporu  
`db2support c:\windows\temp -o collect-db2support-xmeta -d XMETA -c` ... kolektování dat pro IBM podporu pro databázi XMETA  

## Struktura, konfigurační soubory, logy

[Popis adresářů pro DB2](http://www-01.ibm.com/support/knowledgecenter/SSEPGG_10.5.0/com.ibm.db2.luw.qb.server.doc/doc/r0024443.html?cp=SSEPGG_10.5.0)  
`adsm/db2adutl` --- práce s TSM  
`adsm/dsmapipw` ... změna hesla na TSM  
`db2nodes.cfg` ... spuštěné nody  
`$INSTANCE/sqllib/db2systm` ... konfigurace DBM  
`/var/db2/global.reg` ... globální registry - seznam instalací, instancí atd.  
`$INSTANCE/sqllib/db2dump/db2diag.log`  

## Procesy

[DW - Everything You Wanted to Know About DB2 Universal Database Processes](http://www.ibm.com/developerworks/data/library/techarticle/0304chong/0304chong.html)  
`db2fmp` ... proces pro fenced procedures  
`db2sysc` ... proces database manageru (db engine)  
`db2chpw` ... proces, který ověřuje autentifikaci  

## Database Manager

## Start/stop/status Database Manageru

`db2start` ... nastartování DB2 služeb  
`db2start open keystore using HESLO` ... nastartování zakryptované databáze (od 10.5.5)  
`db2stop` ... zastavení DB2 služeb  
`db2level` ... vypíše verzi, fix pack level atd.  
`ipclean` ... zastaví interprocesovou komunikaci mezi procesy  
`db2_kill` ... ekvivalent ipclean + kill -9  
`db2 get instance` ... ukáže, pod jakou (DBM) instancí zrovna operuji  
`db2val -o` ... validace instalace - projde instalační soubory a konfigurace  

## Konfigurace Database Manageru

`db2 attach to INSTANCE` ... připojení k instanci k "show detail" v get dbm cfg  
`db2 get dbm cfg` ... výpis konfigurace managementu instance  
`db2 update dbm cfg using group_plugin NULL` ... nastaví nulovou hodnotu  
`db2set -e` ... zobrazuje/mění parametry prostředí - soubor sqllib/profile.env  
`db2set -i INST` ... zobrazuje/mění parametry instance - soubor sqllib/profile.env  
`db2set -g` ... zobrazuje/mění globální parametry - soubor /var/db2/global.reg  
`db2set DB2COMM=SSL` ... nastaví [síťový parametr](http://www-01.ibm.com/support/knowledgecenter/SSEPGG_9.7.0/com.ibm.db2.luw.admin.regvars.doc/doc/r0005660.html?cp=SSEPGG_9.7.0%2F2-2-7-4-2) pro komunikaci v SSL  

## Nody

`db2 catalog tcpip node db2inst2 remote localhost server 60004` ... zakatalogizuje vzdálený node.  
`db2 list node directory`  

## Databáze

## Připojení k DB2

`db2 connect` ... ukáže info, zda a jak kdo a do jaké DB jsem připojený  
`db2 connect to DATABASE` ... připojí se do databáze, pokud není žádné spojení, stane se DB aktivní  
`db2 connect to DATABASE user cognosdb using PASSWORD` ... připojí se do DB pod specifickým uživatelem  
`db2 connect reset` ... odpojí se z databáze, nechá běžet procesy na pozadí  
`db2 terminate` ... ukončí spojení k db2 včetně procesů na pozadí  
`db2 disconnect current`  

## Práce s databázemi

`db2sampl` ... vytvoří sample databázi  
`db2 uncatalog db DB` ... vyřadí databázi z DBM katalogu  
`db2 catalog db DB as ALIASDB` ... zakatalogizuje databázi do DBM katalogu  
`db2 catalog db DB on node db2inst2`  
`db2 create db MEDB` ... vytvoří databázi MEDB  
`db2 list db directory` ... seznam databází  
`db2 drop database mdmdb` ... smazání databáze  
`db2 -tvsf sample.ddl` ... provede DDL definice  
`db2 restart db DATABASE` ... opraví databázi po nekorektním zastavení (rollbackne nekomitnuté operace)  
`db2 quiesce db DB` ... zakáže databázi otevírat nová spojení pro uživatele, kteří nejsou administrátoři  
`db2 quiesce db sample force connection` ... odpojí současná spojení a zakáže spojení pro neadministrátory  
`db2 UNQUIESCE DATABASE` ... opětovně povolí nová spojení  
`db2 activate db DATABASE` ... aktivuje databázi, i když není žádné spojení  
`db2 deactivate db DB` ... deaktivuje databázi  
`db2look -d simple -e` ... vygeneruje DDL pro zkopírování databáze  

## HADR

`db2 "restore db SAMPLE from /tmp taken at 20150429145726 on /home/db2inst2/AUTOSTORAGE"`  
`db2 "update db cfg for SAMPLE using HADR_LOCAL_HOST localhost HADR_LOCAL_SVC DB2_HADR_STANDBY HADR_REMOTE_HOST localhost HADR_REMOTE_SVC DB2_HADR_PRIMARY HADR_REMOTE_INST db2inst1"`  
`db2 "deactivate db SAMPLE"`  
`db2 "start hadr on db SAMPLE AS STANDBY"`  
`db2pd -d sample -hadr`  
`db2 "start hadr on db SAMPLE AS PRIMARY by force"`  
`db2 "takeover hadr on db SAMPLE"`  
`db2 "takeover hadr on db SAMPLE by force"`  

### LOGy

`db2 update db cfg using LOGARCHOPT1 '/home/ia2mo/nmda_logarch.cfg'` ... změna nastavení  
`DB2 update db cfg using LOCKTIMEOUT 300` (5 min timeout)  
`DB2 update db cfg using LOGFILSIZ 10000` (velikost LOGu 40 MB)  
`DB2 update db cfg using LOGARCHMETH1 TSM` ()  
`db2 update db cfg for DB using TRACKMOD NO immediate` ... deaktivace archivů logu  
`db2 update db cfg for DB using LOGARCHOPT1 NULL immediate` ... deaktivace archivů logu  
`db2 update db cfg for DB using LOGARCHMETH1 OFF immediate` ... deaktivace archivů logu  
`db2 update db cfg for DB using LOGARCHMETH1 "VENDOR:/usr/lib/libnsrdb2.so" logarchopt1 /home/instanceuser/nmda_logarch.cfg immediate`  
`db2 update db cfg for DB using TRACKMOD YES immediate` ...  
`db2 update db cfg for DB using LOGARCHMETH1 disk:/logs` ... zapne archivaci logu do adresáře  
`db2pd -d DB -logs` ... ukáže aktivní logy  
`db2 list history archive log all for ELIXLPDP` ... ukáže zaarchivované logy  
`db2 archive log for db ELIXLPDP` ... zaarchivuje logy  
`db2 "rollforward db  ELIXLPDP to end of logs overflow log path ( /elixdb2/db/loga/ELIXLPDP/OWERFLOW )"` ... provede znovu operace z transakčních logů  

## Konfigurace

`db2 get db cfg for QDB` ... výpis konfigurace pro databázi QDB  
`db2 get admin cfg` ... výpis konfigurace nastavení instance  
`db2 get database manager configuration`  
`db2 update db cfg using STMT_CONC LITERALS` ... mění soubor sqllib/db2systm  
`db2 get db cfg for DB show detail`  
**[Logging](http://www.ibm.com/developerworks/data/library/techarticle/0301kline/0301kline.html)**

## Práce s table space

`db2 list tablespaces`  
`db2pd -db testdb -tablespaces` ... ukáže, v kterých souborech jsou uložené které tabulky  
`db2 "select tabname from syscat.tables where TBSPACEID='19'"` ... seznam tabulek v tablespace 19  
`db2 "select INDNAME from syscat.indexes where TBSPACEID='19'"` ... seznam indexů v tablespace 19  
`db2 LIST TABLESPACES SHOW DETAIL` ... seznam tablespaces a jejich parametry  
`db2 "select TBSP_ID,TBSP_NAME,TBSP_TOTAL_SIZE_KB,TBSP_USED_SIZE_KB,TBSP_FREE_SIZE_KB,TBSP_UTILIZATION_PERCENT from sysibmadm.TBSP_UTILIZATION"` ... velikost a využití tablespace  
`db2 "alter tablespace  TS1 resize (all 85M)"` ... změní velikost table space  
`db2 "alter tablespace for tablespace TS1 reduce (FILE 'file1' 16 M, FILE 'file2' 16 M)"` ... zmenší tablespace, každý soubor o 16 MB  
`db2 -v "alter tablespace TS1 lower high water mark"` ... přesune HWM (high water mark) co nejníže, co to jde  
`db2 -v "alter tablespace DMSTBSPDATA managed by automatic storage"` ... převede tablespace na automatic storage  
`db2 "create system temporary tablespace TEMPSPACE2 pagesize 4096 MANAGED BY AUTOMATIC STORAGE"` ... vytvoří temporary TS spravovaný automaticky  

## Práce s tabulkami

`db2 list tables for all` ... vylistuje tabulky pro všechna schémata  
`db2 list tables for schema ABC` ... vylistuje tabulky pro schéma ABC  
`db2 describe table SCHEMA.TABLE` ... popíše tabulku - sloupce  
`db2 "select tabname from syscat.tables where owner = 'DB2INST1'"` ... vylistuje tabulky konkrétního uživatele  
`db2 "select distinct owner from syscat.tables"` ... vylistuje vlastníky tabulek  
`db2 'create table CMDBTEST ( CMID integer, NAME varchar (255) )'` ... vytvoření tabulky  
`db2 create table employee2 like employee` ... vytvoří kopii tabulky (stejné definice sloupců)  
`db2 "insert into DB2INST.CMDBTEST (CMID, NAME) values (2, 'hatla patla')"`  
`db2 reorg table DB2TEST.TABULKA` ... reorganizace tabulky (defragmentace) - přepisuje nesouvisející bloky do souvislých  
`db2 reorg table DB2TEST.TABULKA inplace` ... online reorganizace tabulky  
`db2pd -d DB -reorg` ... ukáže status reorganizace  
`db2 reorg indexes all for table employee`  
`db2 runstats on table DB2TEST.TABULKA with distribution and sampled detailed indexes all;` ... pustí statistiky, které pak optimalizují SQL dotazy  
`db2 reorgchk current statistics on schema PIMCPDP` ... zjistí statistiky pro celé schéma  
`db2 "runstats on table db2test.employee on ALL columns with distribution on all columns and detailed indexes all"`  
`db2 "select * from sysibmadm.admintabinfo where tabname like 'EMPLOYEE'"` ... ukáže velikosti tabulek  
`db2 "select  type, substr(tabschema,1,12) as tabschema, substr(tabname,1,30) as tabname, substr(base_tabschema,1,12) as base_tabschema, substr(base_tabname,1,30) as base_tabname from syscat.tables where type='A'"` ... ukáže, jaký alias je na jakou tabulku, [syscat.tables](https://www.ibm.com/support/knowledgecenter/SSPT3X_4.0.0/com.ibm.swg.im.infosphere.biginsights.commsql.doc/doc/r0001063.html)  

## Aplikace - připojení

`db2 list applications` ... seznam operací  
`db2 get snapshot for application` ... informace o aplikaci (podle spojení - operace)  
`db2 get snapshot for application agentid 30557` ... ukáže informace o spojení 30557  
`db2 list active databases` ... seznam aktivních databází a počet spojení  

`db2 list db directory` ... ukáže databáze a adresář, kde se nachází  
`db2 list utilities` ... ukáže, jaké nástroje běží (backup atd.)  
`db2 force application "(23453)"` ... ukončí aplikaci s číslem 23453 (appl. handle)  
`db2diag -f` ... ukáže logy  
`./sqllib/db2dump/db2diag.log` ... chyby a statusy DB2 instance  
`db2top -d A2MPIMP` ... ukáže realtime využití databáze  
`db2 list history ALL  for db A2MPIMP` ... ukáže historii všech událostí  
`db2 get snapshot for database manager` ... ukáže snapshot (status, informace) o DB manageru  

## Práce s uživateli a právy

[Popis rolí v DB2](http://www-01.ibm.com/support/knowledgecenter/SSEPGG_9.7.0/com.ibm.db2.luw.admin.sec.doc/doc/c0055206.html)  
[Grafické znázornění rolí v DB2](http://db2commerce.com/2013/03/01/db2-basics-users-authentication-and-authorization/)  
`db2 update dbm cfg using  SYSMAINT_GROUP dbagroup`  
`db2 "grant createin on testdb COGNOSDB to user cognosdb"` ... přidá práva vytvářet tabulky  
`db2 grant connect,secadm on database to user UZIVATEL` ... povolí uživateli UZIVATEL připojit se do DB a mít SECADM práva  
`db2 revoke dbadm on database from user gene` ... odebere práva dbadm uživateli gene  
`db2 select * from SYSCAT.DBAUTH;` ... ukáže práva uživatelů k databázi  
`db2 select * from SYSCAT.TABAUTH;` ... ukáže práva uživatelů k tabulkám a pohledům (view)  
`db2 select * from SYSCAT.COLAUTH;` ... ukáže práva uživatelů ke sloupcům  
`db2 select * from SYSCAT.PACKAGEAUTH;` ... ukáže práva uživatelů k balíčkům  
`db2 select * from SYSCAT.INDEXAUTH;` ... ukáže práva uživatelů k indexům  
`db2 select * from SYSCAT.SCHEMAAUTH;` ... ukáže práva uživatelů ke schématům  
`db2 select * from SYSCAT.PASSTHRUAUTH;` ... ukáže práva uživatelů k serverům  
`db2 select * from SYSCAT.ROUTINEAUTH;` ... ukáže práva uživatelů k rutinám (funkcím, metodám, procedurám)  
`db2 "SELECT * FROM TABLE (SYSPROC.AUTH_LIST_GROUPS_FOR_AUTHID('user'))"` ... ukáže, ke kterým skupinám patří uživatel  
`db2 "grant select on db2inst.test to user test1 with grant option;"`

## Práce s balíčky

`REBIND PACKAGE (USIBMSTODB22.TEST.DSN8BC81.(MAY_VERSION))` ... napojí balíčky aplikace, když se mění balíčky, ale nemění se SQL výrazy (například po restoru DB na jinou verzi DB2)  

## Backup/restore

Pro backup/restore jsou potřeba DBADM práva na databázi a SYSADM-SYSMAIN práva na instanci

`db2 list history backup since 20140809000000 for db DATABAZE1` ... vylistuje všechny backupy od 8. 9. 2014 pro databázi DATABAZE1  
`db2 list history backup all for db DATABAZE1` ... vylistuje všechny backupy pro databázi DATABAZE1  
`db2 backup db DB1 to /mnt/backup_dir` ... provede offline backup  
`db2 backup db DB1 load /usr/lib/libnsrdb2.so open 1 sessions options @nmda_db2.manual.cfg` ... provede backup, načte knihovnu a parametry ze souboru  
`db2 backup db DB1 online to /mnt/dbbackup/ compress INCLUDE LOGS` ... online backup  
`db2 restore database QDB  from /mnt/dbbackup/ taken at TIMESTAMP replace existing` ... restore databáze  
`db2 restore database QDB  logs from /mnt/dbbackup/ taken at TIMESTAMP logtarget /tmp/LOGS replace existing; cp /tmp/LOGS/*LOG /db/log/NODE0000` ... restore databáze s restore LOGů pro rollforward (v případě online backupů)  
`db2 "rollforward db QDB to end of logs and complete"` ... po obnovení LOGů rollforward  
`db2 "rollforward db  ELIXLPDP to end of logs overflow log path ( /elixdb2/db/loga/ELIXLPDP/OWERFLOW ) "` ... rollforward z obnovených archivů  
`db2 "rollforward db ELIXLPDP query status"` ... ukáže info  
`db2ckbkp -h DB.0.db2inst.NODE0000.CATN0000.20150415231913.001` ... informace o backupu  
`db2 "export to table.csv of del select * from employee"` ... export tabulky do souboru  
`db2 "export to table.ixf of ixf select * from employee"` ... export tabulky do souboru, ixf obsahuje definice sloupců  
`db2 "import from file.del of del replace into employee"` ... import do tabulky  
`db2 load from /dev/null of del replace into employees norecoverable` ... vyčistí tabulku rychleji než delete  
`db2adutl query full db SAMPLE verbose` ... ukáže full backupy pro DB SAMPLE na TSM s detaily  
`db2adutl queryaccess for all` ... ukáže práva pro db2adutl  
`db2 "backup database sample online use tsm"` ... backup na TSM  
`$DB2INST/sqllib/adsm/dsmapipw` ... změna hesla TSM  
`vi dsm.sys` ... TSM parametry  
`db2 update db cfg using TSM_MGMTCLASS  DWAIX-TAPE` ... nastavení TSM  
`db2 update db cfg using TSM_NODENAME  AVSDWAIX` ... nastavení TSM  
`db2 update db cfg using TSM_PASSWORD password` ... nastavení TSM  
`db2pd -db ELIXCPDP -fvp lam2` ... ukončí běžící backup nebo archivaci  

## Proměnné, funkce

`db2 set current schema maximo` ... nastaví aktuální schéma  
`db2 "values(current schema)"`  
`db2 "values(current date)"`  

## SQL

`db2 ?` ... nápověda  
`db2 ? recover` ... nápověda k příkazu recover  
`clpplus` ... jako sqlplus  
`db2expln -d SAMPLE -t -q "select * from employee where empno='000010'" -g` ... vysvětlí u zadaného SQL výrazu jeho náročnost a čas  
`db2expln -d SAMPLE -t -f /tmp/test.sql -z ";" -g` ... totéž, ale SQL bere ze souboru  
`select count(*) from NETDB.TBTELMON` ... spočítá řádky v tabulce  
`db2 "select CAST(TRIM(TBSP_NAME) as VARCHAR(20)) from sysibmadm.TBSP_UTILIZATION"` ... zmenší pole sloupce ve výpisu, funkce [CAST](http://www-01.ibm.com/support/knowledgecenter/SSEPGG_9.7.0/com.ibm.db2.luw.sql.ref.doc/doc/r0023459.html?cp=SSEPGG_9.7.0%2F2-10-2-10-2) a [TRIM](http://www-01.ibm.com/support/knowledgecenter/SSEPGG_9.7.0/com.ibm.db2.luw.sql.ref.doc/doc/r0023198.html?cp=SSEPGG_9.7.0%2F2-10-3-2-165)  
`db2 "select char(aaa,15) from SCH.TAB;"` ... zkrátí výpis řetězce na 15 znaků  
`db2 "select * from employee fetch first 1 row only"` ... zobrazí pouze první řádek dat  
`db2 'update "volumes"' "set status='detached' where id ='123'"` ... přepíše hodnotu status u tabulky zadané malými písmeny  
`db2 -x -v "select * from employee"` ... -x nevypíše hlavičku, -v vypíše SQL příkaz  
`db2 +c -m "delete from acl"` ... +c necommitne po provedení SQL, -m ukáže, kolika řádků se to týká  
`db2 rollback` ... rollbackne nekomitnuté operace  
`db2 commit` ... commitne poslední operace  
`db2 list command options` ... nápověda pro přepínače  
`db2 -v is ON` ... přepne výchozí chování pro -v  
`db2 -tf createSchema.DDL` ... spustí dávku DDL (Data Definition Language)  
`db2 -x "select TRIM(tabschema)||'.'||TRIM(tabname) from syscat.tables"` ... trim smaže mezery na konci, || spojí 2 řetězce, výsledek - seznam tabulek  
`db2 "select char(tabname,30),stats_time from syscat.tables where (stats_time < current timestamp -1 day) or ( stats_time is NULL ) and tabschema='DB2TEST'"`  

## SQL výrazy specifické pro DB2

`SELECT * FROM table FETCH FIRST 10 ROWS ONLY` ... prvních 10 řádků  

## Autentifikace, GSS pluginy

[JDBC sample k gssapi_simple](https://www.ibm.com/support/knowledgecenter/SSEPGG_9.7.0/com.ibm.db2.luw.apdv.sample.doc/doc/java_jdbc/s-README.html)
