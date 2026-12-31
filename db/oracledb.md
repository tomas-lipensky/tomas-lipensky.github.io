---
title: oracledb
---

SQL příkazy pro Oracle jsou na stránce [Oracle SQL](oraclesql).

## Externí odkazy

[Úvod](http://www.abclinuxu.cz/clanky/navody/oracle-1-uvod-distribuce-oraclexe) na abc linuxu  
[Rychlejší aplikace](http://www.dbsvet.cz/view.php?cisloclanku=2008112101) na db svete  
[Oracle Database Performance Tuning Guide](http://download.oracle.com/docs/cd/B19306_01/server.102/b14211/toc.htm)  

[Oracle Database Backup and Recovery Basics](http://download.oracle.com/docs/cd/B19306_01/backup.102/b14192.pdf)  
[Oracle Database Backup and Recovery Advanced User's Guide](http://download.oracle.com/docs/cd/B19306_01/backup.102/b14191/toc.htm)  
[SQL*Plus User's Guide and Reference](http://download.oracle.com/docs/cd/B10500_01/server.920/a90842/toc.htm)  
[Oracle Database Security Guide](http://download.oracle.com/docs/cd/B19306_01/network.102/b14266.pdf)  
[Oracle Database Concepts](http://download.oracle.com/docs/cd/B19306_01/server.102/b14220.pdf)  
[Oracle Database Performance Tuning Guide](http://download.oracle.com/docs/cd/B19306_01/server.102/b14211/toc.htm)  
[Oracle 2 Day DBA](http://www.stanford.edu/dept/itss/docs/oracle/10g/server.101/b10742.pdf)  
[Oracle Database Utilities](http://www.stanford.edu/dept/itss/docs/oracle/10g/server.101/b10825.pdf)  
[Oracle Real Application Clusters Installation and Configuration](http://download.oracle.com/docs/html/B10766_08/toc.htm)  

[Oracle Database Upgrade Guide](http://www.oracle.com/pls/db102/homepage)  
[Oracle Database Globalization Support Guide](http://download.oracle.com/docs/cd/B19306_01/server.102/b14225/toc.htm)  
[Pěkný stručný návod na Oracle včetně RMANu](http://www.cuddletech.com/articles/oracle/node1.html)  
[Obrazek](http://a5.sphotos.ak.fbcdn.net/hphotos-ak-snc3/11039_104638359549190_100000090807855_123129_1238581_n.jpg) - jak hezké mohou být sql dotazy  

## Oracle součásti a ovládání Oracle

Oracle Enterprise Manager - webová aplikace na management Oracle databázi v prostředí

### Instalace

`rpm -i oracle-xe-10.2.0.1-1.0.i386.rpm`  
`service oracle-xe configure`  
`touch /home/oracle/.profile`  
`chown oracle:oracle /home/oracle/.profile`  
`echo PATH=$PATH:/usr/lib/oracle/xe/app/oracle/product/10.2.0/server/bin >> /home/oracle/.profile` ... přidá binárky do cesty  
`echo export ORACLE_HOME=/usr/lib/oracle/xe/app/oracle/product/10.2.0/server >> /home/oracle/.profile`  
`echo export ORACLE_SID=XE >> /home/oracle/.profile` ... sdělí Oracle, se kterou databází budu pracovat  
`alias sqlplus="rlwrap sqlplus"` ... historie příkazů v sqlplus ([rlwrap](http://freshmeat.net/projects/rlwrap/))  

`su - oracle`  
`sqlplus / AS SYSDBA`  
nebo [http://127.0.0.1:8080/apex](http://127.0.0.1:8080/apex)  
`opatch lsinventory` ... vypíše všechny nainstalované součásti  
[`opatch apply`](https://taliphakanozturken.wordpress.com/tag/opatch-lsinventory/) ... aplikace patchů  

## Stop/start/status

Start:  
`su - oracle`  
`. oraenv`  
`sqlplus / as sysdba; startup;` ... (nebo `startup nomount`) (spustí se mimo jiné smon)  
`sqlplus / as sysdba; startup pfile=/opt/oracle/product/11.2.0/dbhome_BI/dbs/initorcl.ora` ... spustí se Ora s jiným specifikačním souborem  
`lsnrctl start` ... start listeneru  
`lsnrctl status LISTENER_ABC` ... stav listeneru (portu)  

Status:  
`ps -ef | grep smon`  
`ps -ef | grep tns` ... zda jede listener  
`lsnrctl status`  
`tnsping orcl` ... ping na instanci orcl  

Stop:  
`sqlplus / as sysdba; shutdown immediate;`  
`lsnrctl stop` ... stop listeneru  

## Konfigurace

`cat /etc/oratab` ... SIDy, cesty atd.  
`env | grep ORA` ... ukáže informace z proměnných, s jakou instancí pracuji  
`$ORACLE_HOME/dbs/spfileorcl.ora` ... defaultní specifikační soubor pro instanci  
`sqlplus / as sysdba; create spfile from pfile;` ... vytvoří se výchozí specifikační soubor z aktuálního  
`$ORACLE_HOME/network/admin/listener.ora`  
`$ORACLE_HOME/network/admin/tnsnames.ora`  

### Nástroje

Database Configuration Assistant - DBCA - součást OUI, nebo přístupný pomocí GUI  
Oracle Universal Installer - OUI  
Oracle Application Express ... poslouchá defaultně na http portu 8080  

AWR - Automatic Workload REpository ... monitoruje výkon a hlásí události  
`sqlplus` ... dotazovací interface SQL*Plus  
iSQL*Plus ... webová verze SQL*Plus. Spouští se na adrese `http://localhost:5560/isqlplus`  
[YaSQL](http://sourceforge.net/projects/yasql/) ... Yet Another SQL*Plus - SQL*Plus s historií a ovládáním výstupu při dlouhých výpisech  
`netmgr` ... Oracle Net Manager - konfigurace Oracle, jako Oracle Enterprise Manager  
`DBMS_SERVER_ALERT` ... PL/SQL balíček pro správu alertů systémových událostí  
`DBMS_SESSION`, `DBMS_MONITOR` ... kontrolování SQL trasování  

### Systémové procesy

[https://docs.oracle.com/cloud/latest/db112/CNCPT/process.htm#CNCPT9840](https://docs.oracle.com/cloud/latest/db112/CNCPT/process.htm#CNCPT9840)  

`ps -ef | grep smon` ... ([System MONitor](http://www.orafaq.com/wiki/SMON)) - proces na pozadí - spouští se pro každou instanci. Parametr - běžící instance. SMON provádí recovery, čištění a stará se o extenty  
`ora_mman_INSTANCE` ... ([Memory MANager](http://www.orafaq.com/wiki/MMAN)) - proces instance na pozadí, který se stará o změny velikosti SGA paměti  
`ora_dbw?_INSTANCE` ... ([DataBase Writer](http://www.orafaq.com/wiki/DBWR)) - proces instance na pozadí, který zapisuje z SGA paměti do DB souborů  
`ora_pmon_INSTANCE` ... ([Process MONitor](http://www.orafaq.com/wiki/PMON)) - proces instance na pozadí, který se stará o procesy  

`ora_arc?_INSTANCE` ... (ARChiver) - proces instance na pozadí, který kopíruje logy z REDO do ARCHIVE  
`ora_lgwr_INSTANCE` ... ([LoG WRiter](http://www.orafaq.com/wiki/LGWR)) - proces instance na pozadí, který zapisuje logy do Redologu  
`ora_reco_INSTANCE` ... ([Recovery ORAcle Process](http://www.orafaq.com/wiki/RECO)) - proces instance na pozadí, který řeší konfliktní dotazy  
`ora_mmnl_INSTANCE` ... ([MMoN Lite](http://www.orafaq.com/wiki/MMNL)) - proces instance na pozadí, který pomáhá procesu MMON zapisovat ASH Buffer do AWR tabulek  
`ora_ckpt_INSTANCE` ... ([Oracle Checkpoint Process](http://www.orafaq.com/wiki/CKPT)) - proces instance na pozadí, který dává časové značky do všech datafiles a kontrolních souborů  

`SELECT SID,SERIAL#,STATUS,PROCESS,PROGRAM FROM V$SESSION;` ... seznam procesů, PID a SID  
`SELECT SID,SERIAL#,STATUS FROM V$SESSION WHERE USERNAME='JWARD';` ... ukáže všechny procesy uživatele JWARD  
`SELECT * from V$PROCESS;` ... seznam systémových procesů  
`SELECT * from V$SESS_IO;` ... seznam I/O statistik jednotlivých procesů  
`select * from V$SESSION_LONGOPS;` ... seznam parametrů procesů, které jedou déle než 6 sekund  
`SELECT * from V$SESSION_WAIT;` ... seznam prostředků, či událostí, na které čekají aktivní sessions  
`SELECT * from V$SYSSTAT;` ... statistika systémových událostí  
`SELECT * from V$RESOURCE_LIMIT;` ... seznam omezení zdrojů  
`alter system kill session '21,5';` ... zabije uživatelský proces 'SID,SERIAL#' = '21,5'  
Listener ... `http://localhost:1520/mydb`  

`lsnrctl start/stop/status` ... Listener  
`tnsping localhost` ... test listeneru  
`isqlplusctl start/stop/status` ... iSQL*Plus  
`database listener` ... poslouchá defaultně na portu 1521  
`dbconsole` ... Oracle Manager Console na adrese `http://localhost:5500/em`  
`$ORACLE_HOME/bin/emctl start dbconsole`  
`$ORACLE_HOME/bin/emctl stop dbconsole`  
`$ORACLE_HOME/bin/emctl status dbconsole`  

### Konfigurační soubory Oracle

`$ORACLE_HOME/network/admin/listener.ora` ... konfigurace listeneru  
`$ORACLE_HOME/network/admin/tnsnames.ora` ... konfigurace klientů pro listener  
`/etc/oratab` (`/var/opt/oracle/oratab`) ... konfigurace instancí, obsahuje ORACLE_HOME a ORACLE_SID  
[init.ora](http://www.adp-gmbh.ch/ora/misc/init_params.html) ... inicializační parametry  
`$ORA_TZFILE=$ORACLE_HOME/oracore/zoneinfo/timezone.dat` ... soubor s definicemi zón. Větší soubor je timezlrg.dat, použití má vliv na výkon Oracle  
`$ORACLE_HOME/network/admin/listener.ora` ... soubor s nastavením listeneru  

`SELECT * FROM PRODUCT_COMPONENT_VERSION;` ... ukáže verze všech komponent  
`SELECT * FROM V$VERSION` ... ukáže verzi Oracle  

### Soubory/adresáře

### Logy a alerty

[udump](http://www.orafaq.com/wiki/UDUMP) ... user dump - trace soubory a logy k uživatelským jobům - chyby  
`bdump` ... background dump - trace soubory a logy k jobům na pozadí - chyby  

`cdump` ... core dump - trace soubory a logy k základním jobům - chyby  
`select * from V$LOGFILE;` ... ukáže aktivní LOG soubory  
`select METRICS_NAME,WARNING_VALUE,CRITICAL_VALUE from DBA_THRESHOLDS;` ... alerty, třeba na threshold místa v tablespaces  
`select OBJECT_NAME,MESSAGE_TYPE,METRIC_VALUE,CREATION_TIME from DBA_ALERT_HISTORY;` ... historie alertů  
`select * from V$ALERT_TYPES;` ... typy alertů  
`desc DBA_OUTSTANDING_ALERTS;` ... další tabulka s alerty  
`desc V$METRICNAME;` ... jména metrik  
`desc V$METRIC;` ... metriky  
`desc V$METRIC_HISTORY;`  
`BACKGROUND_DUMP_DEST` ... nastavení dumpu pro bdump  

`USER_DUMP_DEST` ... nastavení udump  
`MAX_DUMP_FILE_SIZE` ... nastavení max. velikosti pro dump  
`SQL_TRACE = TRUE` ... inicializační parametr pro trasování dumpů  
`ALTER SESSION SET SQL_TRACE TRUE;` ... změna trasování za běhu  
`trcsess` ... program Oracle (spouští se z shellu) na čtení trace dumpů  

### SQL Plus - přístup do Oracle

`sqlplus username/password AS SYSDBA` ... spustí sqlplus a připojí se pod uživatelem username jako uživatel SYSDBA  

`sqlplus / AS SYSOPER` ... spustí sqlplus a připojí se pod aktuálním uživatelem jako uživatel SYSOPER  
`sqlplus /NOLOG` ... spustí SQL*Plus a nepřipojuje se do instance  
`desc V$SESSION` ... ukáže popisy proměnných tabulky (náhledu)  
[`column name format a10`](http://download.oracle.com/docs/cd/B19306_01/server.102/b14357/ch12013.htm) ... formát proměnné NAME při výpisu bude 10 znaků  
`column id format 9;` ... nastaví formát sloupce id na číslo  

### Připojení k databázi

`CONNECT user/passwd` ... připojení uživatele user s heslem passwd  

`CONNECT oracle/oracle AS SYSDBA` ... připojí uživatele oracle s právy uživatele SYS (administrátor)  
`CONNECT oracle/oracle AS SYSOPER` ... připojí uživatele oracle s právy na práci s tabulkami  
`CONNECT /` ... připojí se pod aktuálním systémovým uživatelem  
`CONNECT /@net_service` ... připojí se na vzdálenou databázi net_service  
/D

### Instance - proces Oracle, který se může připojit k nějaké databázi a pracuje nad ní

`STARTUP` ... startování instance, hledá SPFILE v $ORACLE_HOME/dbs  
`STARTUP PFILE=/mydb/pfile.ora` ... spustí instanci s inicializačními parametry z /mydb/pfile.ora  
`STARTUP NOMOUNT` ... nastartuje instanci, nenamountuje databáze  

`STARTUP MOUNT` ... nastartuje instanci, namountuje databázi, ale neotevře  
`STARTUP RESTRICT` ... nastartuje instanci, mountuje a otevře databázi, ale omezí připojování jen na uživatele s "RESTRICTED SESSION"  
`STARTUP FORCE` ... nejdříve provede SHUTDOWN ABORT, poté nastartuje instanci  
`STARTUP OPEN RECOVER` ... otevře instanci a zahájí recovery  
`ALTER DATABASE MOUNT` ... namountuje nenamountovanou databázi  
`ALTER DATABASE OPEN` ... otevře namountovanou databázi  
`ALTER DATABASE OPEN READ ONLY` ... otevře namountovanou databázi jen pro čtení  
`ALTER DATABASE CLOSE` ... zavře namountovanou databázi  
`ALTER SYSTEM DISABLE RESTRICTED SESSION;` ... vypne omezené připojování  

`ALTER SYSTEM ENABLE RESTRICTED SESSION;` ... zapne omezené připojování  
`SHUTDOWN` = `SHUTDOWN NORMAL` ... stopování instance, počká až úlohy skončí  
`SHUTDOWN IMMEDIATE` ... stopování instance  
`SHUTDOWN TRANSACTIONAL`  
`SHUTDOWN ABORT`  
`select host_name,instance_name from v$instance;` ... ukáže běžící instance  
`ALTER SESSION DISABLE PARALLEL DML;` ... zakáže paralelní vykonávání SQL příkazů INSERT, UPDATE, DELETE  
`ALTER SESSION ENABLE PARALLEL DDL;` ... povolí paralelní vykonávání SQL příkazů CREATE, ALTER  
`ALTER SESSION ENABLE FORCE PARALLEL QUERY PARALLEL 5;` ... přikáže paralelní vykonávání SQL příkazů QUERY se stupněm paralelismu 5  

### Paměť SGA (System Global Area)

`ALTER SYSTEM SGA_MAX_SIZE` ... změna max. velikosti SGA paměti  
`SELECT SUM(value) FROM V$SGA;` ... celková velikost jednotlivých složek SGA paměti  
`SELECT * FROM V$SGA;` ... výpis jednotlivých složek paměti  
`SELECT * FROM V$SGAINFO;` ... podrobnější výpis jednotlivých složek paměti  
`SELECT * FROM V$SGASTAT;` ... dlouhé statistiky o paměti SGA  
`SELECT * FROM V$SGA_DYNAMIC_COMPONENTS;` ... ukáže informace o jednotlivých dynamických SGA komponentách  
`SELECT * FROM V$SGA_DYNAMIC_FREE_MEMORY;` ... aktuální množství volné paměti, která je k dispozici pro dynamické operace  

`SELECT * FROM V$SGA_RESIZE_OPS;` ... ukáže posledních 400 dynamických změn paměti  
`SELECT * FROM V$SGA_CURRENT_RESIZE_OPS;` ... ukáže probíhající dynamické změny paměti  

### Spouštění SQL, PL/SQL skriptů a shell příkazů

[http://download-west.oracle.com/docs/cd/B12037_01/appdev.101/b10807/toc.htm](http://download-west.oracle.com/docs/cd/B12037_01/appdev.101/b10807/toc.htm)

`@/u01/oracle/rdbms/admin/catalog.sql` ... pustí dávku SQL příkazů  
`!ls` ... spustí příkaz ls z shellu  

### Služby

Interní služby: SYS$BACKGROUND, SYS$USERS  
DBA_SERVICES  
`SELECT * FROM ALL_SERVICES;` ... ALL_SERVICES = V$SERVICES  
V$ACTIVE_SERVICES  
V$SERVICE_STATS  
V$SERVICE_EVENTS  
V$SERVICE_WAIT_CLASSES  
V$SERV_MOD_ACT_STATS  
V$SERVICE_METRICS  

V$SERVICE_METRICS_HISTORY  

V$SESSION  
V$ACTIVE_SESSION_HISTORY  
DBA_RSRC_GROUP_MAPPINGS  
DBA_SCHEDULER_JOB_CLASSES  
DBA_THRESHOLDS  
`SELECT * FROM [DBA_SERVICES,ALL_SERVICES=V$SERVICES,V$ACTIVE_SERVICES,V$SERVICE_STATS,V$SERVICE_EVENTS,V$SERVICE_WAIT_CLASSES,V$SERV_MOD_ACT_STATS,V$SERVICE_METRICS,V$SERVICE_METRICS_HISTORY,V$SESSION,V$ACTIVE_SESSION_HISTORY,DBA_RSRC_GROUP_MAPPINGS,DBA_SCHEDULER_JOB_CLASSES,DBA_THRESHOLDS]` ... výpisy služeb  

## DATABÁZE

### Databáze

Možno použít DBCA - Database Configuration Assistant  
`ALTER DATABASE DEFAULT TEMPORARY TABLESPACE tempts2` ... vytvoří či změní dočasnou tablespace na tempts2. Tato TS musí být již vytvořena  
`ALTER DATABASE SET DEFAULT BIGFILE TABLESPACE` ... dynamicky změní velikost TS na BIGFILE  
`ALTER SYSTEM GLOBAL_NAME` ... změna jména a domény databáze. Musí se pak vypnout DB, předělat kontrolní soubor a znovu spustit  
Vytvoří databázi včetně Control File:

```sql
CREATE DATABASE mydb
  USER SYS IDENTIFIED by heslo1
  USER SYSTEM IDENTIFIED BY heslo2
  LOGFILE GROUP 1 ('/mydb/redo01.log') SIZE 100M,
    GROUP 2 ('/mydb/redo02.log') SIZE 100M,
    GROUP 3 ('/mydb/redo03.log') SIZE 100M
    MAXLOGFILES 5
    MAXLOGMEMBERS 5
    MAXLOGHISTORY 1
    MAXDATAFILES 100
    MAXINSTANCES 1
    CHARACTER SET US7ASCII
    NATIONAL CHARACTER SET AL16UTF16
    DATAFILE '/mydb/system01.dbf' SIZE 325M REUSE
    EXTENT MANAGEMENT LOCAL
    SYSAUX DATAFILE '/mydb/sysaux01.dbf'
    DEFAULT TABLESPACE tbs_1
    DEFAULT TEMPORARY TABLESPACE temts1
      TEMPFILE '/mydb/temp01.dbf'
      SIZE 20M REUSE
    UNDO TABLESPACE undotbs
      DATAFILE '/mydb/undotbs01.dbf'
      SIZE 20M REUSE AUTOEXTEND ON MAXSIZE UNLIMITED;
```

#### Jednodušší vytvoření DB

`CREATE DATABASE mydb2;` ... vytvoří databázi mydb2, s TS: SYSTEM, SYSAUX v DB_CREATE_FILE_DEST a REDO + Control files tolikrát, kolik je definováno DB_CREATE_ONLINE_LOG_DEST_n v této lokaci. Vše velikosti 100MB. Pokud je UNDO_MANAGEMENT povolen, vytvoří se i UNDO TS o velikosti 10MB.  
`DROP DATABASE;` ... smazání databáze včetně datafile, redologs souborů, control files a souboru s inicializačními parametry  
`SELECT PROPERTY_VALUE FROM DATABASE_PROPERTIES WHERE PROPERTY_NAME = 'DEFAULT_TBS_TYPE';`  
`SELECT NAME,DBID,OPEN_MODE,LOG_MODE FROM V$DATABASE;` ... seznam databází  
`SELECT * from V$DATABASE;` ... základní parametry k databázím  
`SELECT * FROM GLOBAL_NAME` ... ukáže jméno databáze  
`select NAME from V$DATAFILE;` ... seznam datových souborů  

#### Parametry pro CREATE DATABASE

`RESETLOGS` ... Oracle vytvoří sám soubory pro REDO  
`NORESETLOGS` ... REDO soubory se musí specifikovat při vytváření DB pomocí klíčového slova LOGFILE  

Vytvoření kontrolního souboru (například při poškození. Vytvoří se kontrolní soubor uvedený v PF dané databáze):

```sql
CREATE CONTROLFILE
SET DATABASE prod
LOGFILE GROUP 1 ('/ora/redo1-1.dbf', '/ora/redo1-2.dbf'),
GROUP 2 ('/ora/redo2-1.dbf', '/ora/redo2-2.dbf')
RESETLOGS
DATAFILE '/ora/system.dbf' SIZE 3M, '/ora/users.dbf' SIZE 5M
MAXLOGFILES 50
MAXLOGMEMBERS 3
MAXLOGHISTORY 4000
MAXDATAFILES 200
MAXINSTANCES 6
ARCHIVELOG;
```

`ALTER DATABASE BACKUP CONTROLFILE to '/ora/control.bkp';` ... vytvoří zálohu kontrolního souboru  
`ALTER DATABASE BACKUP CONTROLFILE to TRACE;` ... vytvoří sekvenci SQL příkazů, která dokáže vytvořit současný kontrolní soubor  
`alter database datafile '/oracle/FIN02/system/system02.dbf' resize 1000M;` ... změní velikost datového souboru  
`SELECT * FROM V$CONTROLFILE;` ... seznam kontrolních souborů  
`select VALUE from V$PARAMETER where name = 'control_files';` ... ukáže název kontrolního souboru pro databázi  

### SPF - Server Parameter File, PF a IPF - Initialisation PF

Binární soubor s inicializačními parametry pro instanci, který se spustí automaticky při STARTUP a nachází se na straně serveru. Pokud neexistuje, musí se při startu instance uvést název textového souboru PFILE (parametr file), který může být na straně klienta, ne serveru. Pokud není ve výchozím umístění, musí se definovat SPFILE před spuštěním instance.  
`CREATE SPFILE='/oracle/dbs/spfilemydb.ora' FROM PFILE='/oracle/admin/initmydb/scripts/init.ora'; SHUTDOWN; EXIT` ... vytvoří SPF, při příštím startu se použije SPF (viz [init.ora](init.ora.html))  
`CREATE SPFILE FROM PFILE=/oracle/admin/initmydb/scripts/init.ora; SHUTDOWN; EXIT` ... vytvoří standardní SPFILE (spfile$ORACLE_SID.ora)  
`CREATE PFILE='/tmp/pfile.ora' FROM SPFILE;` ... vyexportuje aktivní SPF do textového PFILE  
`ALTER SESSION` ... mění parametry pro aktuální session (například DB_CREATE_*)  
`ALTER SYSTEM` ... mění parametry  
`ALTER SYSTEM SCOPE=SPFILE` ... změní parametry v SPFILE  
`ALTER SYSTEM SET JOB_QUEUE_PROCESSES=50 COMMENT='temporary change 13/12/2010' SCOPE=MEMORY` ... změní max. počet frontových procesů, SCOPE může být MEMORY, SPFILE, BOTH a nastavuje, kde se provede změna  

`ALTER SYSTEM SET LOG_ARCHIVE_DEST_4='LOCATION=/u02/oracle/rbdb1/' MANDATORY,'REOPEN=2' SCOPE=SPFILE` ... specifikuje, kam se bude ukládat archiv logů č. 4  
`ALTER SYSTEM SET LOG_ARCHIVE_DEST_4=''` ... smazání parametru  
`ALTER SYSTEM SET DB_BLOCK_CHECKSUM TRUE;` ... dynamicky přepne přepínač  
`SHOW PARAMETERS` ... ukáže aktuální parametry  
`SELECT * FROM V$PARAMETER` ... ukáže aktuální parametry  
`SELECT * FROM V$PARAMETER2` ... ukáže aktuální parametry, parametry v řádcích  
`SHOW PARAMETERS SPFILE;` ... ukáže lokaci SPF, který se používá  
`SELECT * FROM V$SPPARAMETER;` ... ukáže parametry SPF, který se používá  

### Parametry pro inicializační soubory - PF (Parameter File)

`SGA_MAX_SIZE` ... maximální velikost SGA paměti  
`PROCESSES = 60` ... maximální počet současně spuštěných procesů Oracle k instanci v OS  
`UNDO_MANAGEMENT AUTO` ... nastavení undo politiky. Volby AUTO, nebo MANUAL  
`COMPATIBLE = 9.2.0.2` ... nastavení kompatibility souborů a zapnutí/vypnutí nových vlastností  
`LICENSE_MAX_USERS = 200` ... nastavení max. počtu uživatelů  
`LICENSE_MAX_SESSIONS = 1000` ... v Oracle menším než 10, omezení počtu spojení  
`DB_CREATE_FILE_DEST` ... Oracle bude sám spravovat datové soubory  
`DB_ONLINE_LOG_DEST_3` ... Oracle bude sám spravovat 3 redo logy?  

`DB_FILES 100` ... počet souborů, které se alokují v SGA pro datové soubory  
`DB_BLOCK_CHECKSUM TRUE` ... automaticky testuje checksum datafiles. Pomalejší, ale odhalí chyby  
`DB_RECOVERY_FILE_DEST_SIZE` ... velikost místa, které může Oracle využít na Flash recovery area  
`DB_CREATE_FILE_DEST='/a1';` ... výchozí adresář, kam Oracle při operaci CREATE bude vytvářet datové soubory a dočasné soubory, pokud není zadána cesta/soubor. Pokud není definováno DB_CREATE_ONLINE_LOG_DEST_n, pak i pro REDO logy a kontrolní soubory.  
`DB_CREATE_ONLINE_LOG_DEST_n = '/a2';` ... výchozí adresář, kam se ukládají REDO logy a kontrolní soubory (control files) při operaci CREATE, pokud není zadán adresář/soubor. n může být 1-5  
`DB_RECOVERY_FILE_DEST = '/a3'` ... adresář, kam bude Oracle defaultně ukládat RMAN zálohy, flashback logy a archivy, pokud se nezadá adresář/jméno souboru. Pokud není nadefinováno DB_CREATE_ONLINE_LOG_DEST_n, pak také REDO logy a ovládací soubory (control files)  
`DB_RECOVERY_FILE_DEST` ... oblast (adresář), kde bude Oracle používat, vytvářet a spravovat soubory k zálohám a obnově (REDO TS, ...) - Flash recovery area. Musí být nejdříve nadefinována velikost  
`LOG_ARCHIVE_DEST_n` ... oblast pro ARCHIVy, nesmí být nastaveno zároveň s DB_RECOVERY_FILE_DEST, nebo LOG_ARCHIVE_DEST_n musí být rovno 'LOCATION=USE_DB_RECOVERY_FILE_DEST'  
`LOG_ARCHIVE_DUPLEX_SET` ... oblast pro mirrorované ARCHIVy, nesmí být nastaveno zároveň s DB_RECOVERY_FILE_DEST  

`ARCHIVE_DEST_n`  
`DISPATCHERS="(ADDRESS=(PROTOCOL=TCP)(HOST=144.25.16.201)(PORT=5000))(DISPATCHERS=2)"` ... konfigurace 2 dispatcherů, kteří poslouchají TCP na addr. 144.25.16.201 na portu 5000  
`UNDO_TABLESPACE=undotbs_01` ... undo tabulkový prostor - pokud neexistuje, UNDO_MANAGEMENT se nespustí. Dynamický parametr, používá se, když je více undo TS  
`UNDO_RETENTION=1800` ... minimální čas, po který se ukládají data do undo tabulkového prostoru při vykonávání příkazů, 900 výchozí hodnota. Dynamický parametr  

### Parametry DB

`USER SYS IDENTIFIED BY heslo1` ... zabezpečení uživatele heslem heslo1  
`DATAFILE` ... definování parametru, či datafile pro SYSTEM TS, pokud není uvedeno, Oracle vytvoří a spravuje soubor + TS sám  
`EXTENT MANAGEMENT LOCAL` ... lokálně spravovaný tablespace SYSTEM, když není EXTENT MANAGEMENT LOCAL při vytváření DB, Oracle vytvoří defaultně "slovníkově spravovaný" SYSTEM tablespace. Pokud se zadá, nejde konvertovat zpět na dictionary-managed tablespace  

`LOGFILE` ... definování parametru, či datafile pro REDO TS, pokud není uvedeno, Oracle vytvoří a spravuje 2 REDO TS a soubory sám  
`(SMALLFILE|BIGFILE) DEFAULT TEMPORARY TABLESPACE` ... defaultní tablespace pro dočasné operace. Není-li zadáno, uživatelé, kteří nemají specifikováno jinak, používají SYSTEM tablespace - nedoporučuje se. Pokud se použije Local Management, DEFAULT TEMPORARY TS se musí nadefinovat. Pokud je locally managed, pak default TS musí být taky lokálně spravovaný. Pokud se nezadá TEMPFILE, systém vytvoří soubor sám.  
`(SMALLFILE|BIGFILE) UNDO TABLESPACE` ... definování parametru, či datafile pro undo tablespace (undo management). Nezadá-li se při vytváření DB, pod jménem SYS_UNDOTBS a není-li specifikován DATAFILE, systém vytvoří soubor sám. Není-li UNDO definována, zaznamenávají se akce do SYSTEM TS  
`SYSAUX TABLESPACE` ... definování parametru, či datafile pro SYSAUX tablespace. Není-li definována při vytváření DB, Oracle vytvoří TS a soubor automaticky sám  
`DEFAULT TABLESPACE` ... defaultní tablespace pro nesystémové uživatele, kteří nemají specificky nastavené tablespace. Pokud se nenastaví, používají tablespace SYSTEM - nedoporučuje se  
`CONTROL_FILES` ... definování kontrolních souborů pro databázi. Není-li specifikováno, Oracle vytvoří sám  
`SET DEFAULT BIGFILE DATABASE` ... nastaví velikost TS na big - každý soubor může mít až 4G bloků, oproti 4M při small  
`SET TIME_ZONE` ... nastaví časovou zónu. Pokud se nenastaví, použije se výchozí. Časová zóna jde změnit přes ALTER SESSION. Definice zón jsou v souboru $ORA_TZFILE  
`SELECT * FROM V$TIMEZONE_NAMES` ... seznam časových zón  

`NOLOGGING` ... donutí databázi nelogovat některé činnosti do REDO  
`(NO) FORCE LOGGING` ...  
`NOARCHIVELOG` ... nepoužívá se archiv  
`MAXLOGFILES 5` ... maximální počet redologů  
`MAXLOGMEMBERS 5` ... maximální počet členů v REDO LOG skupině  
`MAXLOGHISTORY 1` ...  
`MAXDATAFILES 100` ... maximální počet datových souborů  
`MAXINSTANCES 1` ... maximální počet instancí, které se dají spouštět nad databází  
`DB_BLOCK_SIZE 4096` ... velikost bloku 4096b pro SYSTEM TS. Používá se i jako výchozí nastavení pro ostatní TS  
`READ_ONLY_OPEN_DELAYED=TRUE` ... při otevírání databáze nečte read only datové soubory, jen když jsou potřeba  

/

### Tablespace - Tabulkové prostory

[http://aov.webzdarma.cz/oracle/tablespaces.html](http://aov.webzdarma.cz/oracle/tablespaces.html)  

Tabulky mají uložená data v tabulkových prostorech (Tablespace - TS - TBS) v datových segmentech. Datový segment je množina extentů (rozsahů), které mohou být v různých datových souborech na různých místech. Datový extent je souvislý úsek datových bloků.
Pokud se při tvorbě TS nezadá jméno souboru včetně cesty, Oracle vytvoří sám datový soubor v adresáři definovaném v jedné z proměnných DB_CREATE_FILE_DEST, DB_CREATE_ONLINE_LOG_DEST_n, DB_RECOVERY_FILE_DEST. Soubory jsou pak ukladany například do DB_CREATE_FILE_DEST/DB_UNIQUE_NAME/datafile/o1_mf_tbs1_1ixd90q.dbf.

`alter system set DB_CREATE_FILE_DEST='/a1';` ... výchozí adresář, kam Oracle při operaci CREATE bude vytvářet datové soubory a dočasné soubory, pokud není zadána cesta/soubor. Pokud není definováno DB_CREATE_ONLINE_LOG_DEST_n, pak i pro REDO logy a kontrolní soubory.  
`alter system set DB_CREATE_ONLINE_LOG_DEST_n = '/a2';` ... výchozí adresář, kam se ukládají REDO logy a kontrolní soubory (control files) při operaci CREATE, pokud není zadán adresář/soubor. n může být 1-5  
`alter system set DB_RECOVERY_FILE_DEST = '/a3';` ... adresář, kam bude Oracle defaultně ukládat RMAN zálohy, flashback logy a archivy, pokud se nezadá adresář/jméno souboru. Pokud není nadefinováno DB_CREATE_ONLINE_LOG_DEST_n, pak také REDO logy a ovládací soubory (control files)  
`alter session set DB_RECOVERY_FILE_DEST = '/a3';` ... další možnost změny parametru  
`CREATE TABLESPACE users;` ... vytvoří tabulkový prostor 'users'. Datový soubor bude vytvořen automaticky  
`create tablespace users SIZE 25M REUSE AUTOEXTEND on NEXT 1280K MAXSIZE UNLIMITED;` ... vytvoří tabulkový prostor o velikosti 25 MB, který se v případě potřeby rozšíří vždy o 1280 KB. Maximální velikost není stanovena  

`create tablespace tblspc DATAFILE '/oradata/tblspc.dbf';` ... vytvoří se tabulkový prostor a vytvoří se pro něj datový soubor, který nesmí existovat  
`create tablespace tblspc datafile '/oradata/tblspc.dbf' REUSE;` ... vytvoří tabulkový prostor a použije zadaný soubor, i když už existuje  
`create tablespace tblspc size 500K EXTENT MANAGEMENT LOCAL AUTOALLOCATE;` ... vytvoří lokálně spravovaný tablespace, jehož velikost extentů se při rozšíření určí automaticky. Používá se, když je v tablespace mnoho objektů různých velikostí - VÝCHOZÍ nastavení, když není uveden MANAGEMENT tablespace, nebo když není nastavena metoda AUTO či manual. Lokálně spravované extenty mají data o extentech uložená v bitmapě přímo v tablespace.  
`create tablespace tblspc size 50M EXTENT MANAGEMENT LOCAL UNIFORM SIZE 128K;` ... vytvoří lokálně spravovaný tabulkový prostor, který se při rozšíření bude rozšiřovat extenty o fixní velikosti 128 kB  
`create tablespace tblspc SEGMENT SPACE MANAGEMENT MANUAL;` ... vytvoří tabulkový prostor, kde se volné místo v segmentech spravuje manuálně. VÝCHOZÍ nastavení, vyžaduje nastavení parametrů PCTUSED, FREELISTS a FREELIST GROUPS pro schéma objektů  
`create tablespace tblspc SEGMENT SPACE MANAGEMENT AUTO;` ... vytvoří tabulkový prostor, kde se volné místo v segmentech spravuje automaticky. Nevyžaduje nastavování dalších parametrů  
`create tablespace tblspc TABLESPACE GROUP tblgroup1;` ... vytvoří tabulkový prostor a přidá jej do skupiny tabulkových prostorů tblgroup1  
`create tablespace tblspc DB_BLOCK_SIZE 8K;` ... vytvoří tabulkový prostor a nastaví velikost bloku jinou, než výchozí  
`create tablespace tblspc LOGGING` ... vytvoří tabulkový prostor a zapne logování do REDO logu (výchozí hodnota, není-li uvedeno vůbec)  

`create tablespace tblspc FORCE LOGGING` ... vytvoří tablespace a vynutí logování všech operací. Hodí se v případě STANDBY databází  
`create tablespace tblspc NOLOGGING` ... vytvoří tabulkový prostor a zakáže logování do REDO logu  
`create tablespace dctspc size 50M EXTENT MANAGEMENT DICTIONARY DEFAULT STORAGE (INITIAL 50K NEXT 50K MINEXTENTS 2 MAXEXTENTS 50 PCTINCREASE 0);` ... vytvoří tablespace se slovníkově spravovanými extenty. DEFAULT STORAGE je nastavení segmentu, INITIAL je velikost prvního extentu, NEXT je velikost dalšího extentu, MINEXTENTS je min. počet extentů, MAXEXTENTS je max. počet extentů, PCTINCREASE je procentuální nárůst velikosti každého dalšího extentu  
`create BIGFILE tablespace bigspc;` ... vytvoří tabulkový prostor s jedním souborem typu BIG, který může dosahovat obrovských velikostí (desítky TB). Je automaticky typu EXTENT MANAGEMENT LOCAL a SEGMENT SPACE MANAGEMENT AUTO a nemůže být jinak  
`CREATE TEMPORARY TABLESPACE tmpspc;` ... vytvoří (další) dočasný tablespace, který slouží pro uchování dočasných dat například při SORT funkci. Data zanikají s session.  
`create bigfile temporary tablespace bigtmpspc;` ... vytvoří dočasný tabulkový prostor s parametrem BIGFILE  
`create temporary tablespace tmpspct TEMPFILE '/u2/data/tmpspc.dbf' REUSE;` ... vytvoří tablespace pro dočasná data, specifikuje se datový soubor. Soubor se přepíše, když existuje.  
`create temporary tablespace tmpspct SIZE 20M EXTENT MANAGEMENT LOCAL UNIFORM SIZE 16MB;` ... vytvoří se dočasný tabulkový prostor o daných parametrech (autoallocate nemůže být použito u temp tablespace)  
`create temporary tablespace tmpspc TABLESPACE GROUP tmpgroup1;` ... vytvoří dočasný tabulkový prostor a zároveň ho zařadí do skupiny tablespace  

`ALTER TABLESPACE tblspc ADD DATAFILE '/u2/data/tblspc2.dbf' SIZE 100M;` ... změní tabulkový prostor tblspc tak, že přidá datový soubor o velikosti 100MB  
`alter tablespace tblspc TEMPORARY;` ... změní tabulkový prostor na dočasný tabulkový prostor  
`alter tablespace tblspc TABLESPACE GROUP tblgroup1;` ... přidá tabulkový prostor do skupiny tabulkových prostorů  
`alter tablespace tblspc TABLESPACE GROUP '';` ... odebere tabulkový prostor ze skupiny tabulkových prostorů  
`alter tablespace tblspc RENAME TO users;` ... přejmenuje tabulkový prostor (parametr COMPATIBLE musí být >= 10)  
`alter tablespace tblspc RENAME DATAFILE '/u1/1.dbf' '/u1/2.dbf' TO '/u2/1.dbf' '/u2/2.dbf';` ... přejmenuje datové soubory v definicích, po té, co jsou fyzicky přejmenované. Musí být v OFFLINE  
`alter tablespace users OFFLINE NORMAL;` ... přepne tabulkový prostor do offline.  
`alter tablespace users OFFLINE TEMPORARY;` ... přepne tabulkový prostor do offline. Jsou-li některé soubory offline kvůli chybě zápisu, musí se pak udělat recovery před online  

`alter tablespace users OFFLINE IMMEDIATE;` ... přepne tabulkový prostor do offline, nezapíše checkpointy a musí se udělat recovery před online.  
`alter tablespace users ONLINE;` ... přepne tabulkový prostor do online.  
`alter tablespace tblspc READ ONLY;` ... přepne tabulkový prostor pouze do čtecího módu (zakáže zápis) (COMPATIBLE musí být větší nebo rovno 8.1.0)  
`alter tablespace tblspc READ WRITE;` ... přepne tabulkový prostor do módu čtení i zápis  
`alter tablespace bigspc RESIZE 80G;` ... změní velikost datového souboru u velkého tabulkového prostoru na 80 GB  
`alter tablespace bigspc AUTOEXTEND ON NEXT 10GB;` ... zapne automatické zvětšování o 10 GB  
`alter tablespace bigspc AUTOEXTEND ON NEXT 10GB MAXSIZE 100GB;` ... zapne automatické zvětšování o 10 GB, max. velikost 100GB  
`alter tablespace dctspc DEFAULT STORAGE (NEXT 100K);` ... změní parametr NEXT u slovníkově spravovaných extentů  
`alter tablespace dctspc COALESCE;` ... provede sloučení sousedních volných extentů  

`alter tablespace tmpspc ADD TEMPFILE '/oradata/tmpfile2.dbf' SIZE 18M;` ... přidá do dočasného tabulkového prostoru tmpspc další datový soubor o velikosti 18MB  
`ALTER DATABASE TEMPFILE '/oradata/tmpfile2.dbf' OFFLINE;` ... dočasně vypne používání datového souboru  
`alter database tempfile '/oradata/tmpfile2.dbf' ONLINE;` ... opět zapne používání datového souboru  
`alter database tempfile '/oradata/tmpspc.dbf' RESIZE 18M;` ... změní velikost datového souboru  
`alter database tempfile '/oradata/tmpfile2.dbf' DROP INCLUDING DATAFILES;` ... vyloučí datový soubor z používání a navíc jej smaže z disku  
`alter database XE DEFAULT TEMPORARY TABLESPACE tmpgroup1;` ... nastaví výchozí dočasný prostor na skupinu tmpgroup1  
`alter database DATAFILE '/u2/data/tblspc2.dbf' AUTOEXTEND OFF;` ... vypne automatické zvětšování  
`alter database DATAFILE '/u2/data/tblspc2.dbf' RESIZE 100M;` ... manuálně změní velikost datového souboru  
`alter database DATAFILE '/u2/data/tblspc2.dbf' OFFLINE FOR DROP;` ... změní datový soubor do OFFLINE, i když nejde dopsat logy. Datafile nepůjde dát do online, dá se jen smazat  

`alter database RENAME DATAFILE '/u1/1.dbf' '/u1/2.dbf' TO '/u2/1.dbf' '/u2/2.dbf';` ... přejmenuje datové soubory v definicích, po té, co jsou fyzicky přejmenované. Musí být v OFFLINE  
`DROP TABLESPACE users;` ... zruší prázdný tabulkový prostor  
`drop tablespace users INCLUDING CONTENTS;` ... zruší tabulkový prostor, i když není prázdný  
`drop tablespace users INCLUDING CONTENTS AND DATAFILES;` ... zruší tabulkový prostor, i když není prázdný, a smaže i datové soubory  
`SELECT * FROM V$TABLESPACE;` ... ukáže všechny tablespace  
`select PROPERTY_NAME,PROPERTY_VALUE FROM DATABASE_PROPERTIES where PROPERTY_NAME like 'DEFAULT_%_TABLESPACE';` ... vypíše dočasné TS  
`select * from DBA_TABLESPACES;` ... informace o databázových tabulkových prostorech, velikosti, statusu a pod.  
`select * from USER_TABLESPACES;` ... informace o uživatelských tabulkových prostorech, velikosti, statusu a pod.  

`select * from DBA_TABLESPACE_GROUPS;` ... seznam skupin tabulkových prostorů  
`select * from DBA_SEGMENTS;` ... seznam všech segmentů DB tabulkových prostorů  
`select * from USER_SEGMENTS;` ... seznam všech segmentů uživatelských tabulkových prostorů  
`select * from DBA_EXTENTS;` ... seznam všech extentů DB tabulkových prostorů  
`select * from USER_EXTENTS;` ... seznam všech extentů uživatelských tabulkových prostorů  
`select TABLESPACE_NAME "TABLESPACE",FILE_ID,COUNT(*) "PIECES",MAX(blocks) "MAXIMUM",SUM(blocks) "TOTAL" from DBA_FREE_SPACE group by TABLESPACE_NAME, FILE_ID;` ... seznam všech volných míst DB tabulkových prostorů a statistiky  
`select * from USER_FREE_SPACE;` ... seznam všech volných míst uživatelských tabulkových prostorů  
`select NAME from V$DATAFILE;` ... seznam jednotlivých datových souborů tabulkových prostorů  
`select NAME from V$TEMPFILE;` ... seznam jednotlivých datových souborů dočasných tabulkových prostorů  

`select * from DBA_DATA_FILES;` ... seznam jednotlivých tabulkových prostorů, datových souborů a jejich parametry  
`select * from DBA_TEMP_FILES;` ... seznam jednotlivých dočasných tabulkových prostorů, datových souborů a jejich parametry  
`select USERNAME,ACCOUNT_STATUS,DEFAULT_TABLESPACE from DBA_USERS;` ... ukáže, který uživatel standardně zapisuje do jakého tabulkového prostoru  
`select * from DBA_TS_QUOTAS;` ... ukáže kvóty na tabulkové prostory  
`select BLOCK_ID, BYTES, BLOCKS from DBA_FREE_SPACE where TABLESPACE_NAME='dctspc' order by BLOCK_ID;` ... vypíše seznam volných extentů ve slovníkově spravovaném tablespace  
`select * from DBA_FREE_SPACE_COALESCED` ... výpis parametrů pro slučování sousedních volných extentů  
`select * from V$SYSAUX_OCCUPANTS;` ... ukáže, jaké tabulky obsahuje SYSAUX  
`select * from V$TRANSPORTABLE_PLATFORM;` ... seznam formátů pro exportování tabulkových prostorů  
`EXECUTE DBMS_SPACE_ADMIN.SEGMENT_VERIFY('SYSTEM');` ... součást balíčku DBMS_SPACE_ADMIN - otestuje všechny segmenty  

`EXECUTE DBMS_SPACE_ADMIN.SEGMENT_CORRUPT('SYSTEM');` ... součást balíčku DBMS_SPACE_ADMIN - označí špatné segmenty  
`EXECUTE DBMS_SPACE_ADMIN.SEGMENT_DROP_CORRUPT('SYSTEM');` ... součást balíčku DBMS_SPACE_ADMIN - smaže segmenty označené jako corrupt  
`EXECUTE DBMS_SPACE_ADMIN.TABLESPACE_REBUILD_QUOTAS('SYSTEM');` ... součást balíčku DBMS_SPACE_ADMIN - znovu vytvoří kvóty  
`EXECUTE DBMS_SPACE_ADMIN.TABLESPACE_MIGRATE_FROM_LOCAL('SYSTEM');` ... součást balíčku DBMS_SPACE_ADMIN - převod z locally managed tablespace  
`EXECUTE DBMS_SPACE_ADMIN.TABLESPACE_MIGRATE_TO_LOCAL('SYSTEM');` ... součást balíčku DBMS_SPACE_ADMIN - převod na locally managed tablespace  
`EXECUTE DBMS_TTS.TRANSPORT_SET_CHECK('tblspc1,tblspc2', TRUE);` ... otestuje, zda tabulkové prostory neobsahují odkazy na data v jiných tabulkových prostorech a zda mohou být transportovány. Výstup jde do TRANSPORT_SET_VIOLATIONS  

### [REDO Log](http://www.adp-gmbh.ch/ora/concepts/online_redo_logs.html)

Parametry databáze (v PF): NOARCHIVELOG, ARCHIVELOG  

`ALTER SYSTEM SET ARCHIVE_LAG_TARGET=1800;` ... změní čas, po kterém se rotují REDO logy  
`alter database archivelog;` ... povolí archivaci (databáze musí být vypnutá)  
`ALTER DATABASE ADD LOGFILE ('/ora/1.rdo', '/ora/2.rdo') SIZE 500K;` ... přidá do databáze 2 REDO logy  
`ALTER DATABASE ADD LOGFILE GROUP 10 ('/ora/g10l1.rdo', '/ora/g10l2.rdo') SIZE 500K;` ... přidá skupinu REDO logů do databáze  
`ALTER DATABASE ADD LOGFILE MEMBER '/ora/G10l3.rdo' to GROUP 10;` ... přidá další datafile do REDO skupiny 10  
`ALTER DATABASE ADD LOGFILE MEMBER '/ora/G10l3.rdo' to ('/ora/g10l1.rdo', '/ora/g10l2.rdo')` ... jiný způsob přidání datového souboru do skupiny REDO logů  
`ALTER DATABASE RENAME FILE '/ora/G10l3.rdo' TO '/ora2/g10l3.rdo';` ... přejmenuje REDO log (musí být přejmenován soubor na systému a zavřena databáze)  
`ALTER DATABASE DROP LOGFILE GROUP 3;` ... smaže REDO skupinu 3  
`ALTER DATABASE DROP LOGFILE MEMBER '/ora2/g10l3.log';` ... smaže člena REDO skupiny  

`ALTER DATABASE CLEAR LOGFILE GROUP 3;` ... vyčistí / promazává logy ve skupině 3  
`ALTER DATABASE CLEAR LOGFILE UNARCHIVED GROUP 3;` ... vyčistí / promazává logy ve skupině 3, která nebyla archivována  
`ALTER DATABASE CLEAR LOGFILE UNRECOVERABLE DATAFILE '/ora/a.rdo';` ... vymaže redo v offline databázi, když ji chci dát do online a REDO log je poškozený  
`alter database OPEN RESETLOGS;` ... vytvoří se další REDO logy v DB_CREATE_ONLINE_LOG_DEST_n  
`ALTER SYSTEM SET DB_BLOCK_CHECKSUM=OFF;` ... vypne kontrolu bloků v REDO logách  
`ALTER SYSTEM SWITCH LOGFILE;` ... přinutí změnit používání redologů na další soubor  
`select member from v$logfile;` ... ukáže, ve kterém souboru je redolog tablespace  
`select status from v$log;` ... ukáže status REDO logů  
`select * from V$LOG_HISTORY;` ... výpis historie změn v redo logách  

### Archiv Redologů

`select log_mode from v$database;` ... stav archivu  
`show parameter log_archive_start;` ... ukáže, zda se archiv startuje při startu instance  
`alter database archivelog;` ... při neotevřené databázi zapne archivování REDO logů  
`alter database archivelog manual;` ... zapne manuální archivování REDO logů  
`ALTER SYSTEM ARCHIVE LOG ALL;` ... zaarchivuje aktuální REDO logy  
`ALTER SYSTEM SET LOG_ARCHIVE_MAX_PROCESSES=3;` ... změní maximální počet ARC procesů  
`ALTER SYSTEM SET LOG_ARCHIVE_DEST_4='LOCATION=/u02/oracle/rbdb1/'` ... specifikuje lokaci archivu č. 4  

`ALTER SYSTEM SET LOG_ARCHIVE_DEST_4='LOCATION=/u02/oracle/rbdb1/ MANDATORY'` ... specifikuje lokaci archivu č. 4 a nastaví, že zápis do něj je povinný  
`ALTER SYSTEM SET LOG_ARCHIVE_DEST_5='SERVICE=standby1';` ... specifikuje, že archiv 5 bude zálohovat na "standby1" z tnsnames.ora  
`ALTER SYSTEM SET LOG_ARCHIVE_FORMAT='arch_%t_%s_%r.dbf';` ... specifikuje formát jména souboru archivu  
`alter system archive log start;` ... automatický start archivu, nebo to stejně lze nastavit v init.ora  
`alter system set LOG_ARCHIVE_DEST = '/arch1';` ... zapne jen jeden/2 archivy, nastaví jejich lokaci  
`alter system set LOG_ARCHIVE_DUPLEX_DEST = '/arch2';` ... přidá k 1 archivu druhý, záložní  
`alter system set LOG_ARCHIVE_MIN_SUCCEED_DEST=3;` ... nastaví, že se musí podařit zápis minimálně do 3 destinací archivu  
`alter system set LOG_ARCHIVE_TRACE=12;` ... nastaví úroveň logování událostí při archivaci  
`archive log list;` ... ukáže stav archivu a zda je archivace zapnuta  

`recover database until cancel;` ... obnova z archivu?  
`select DEST_ID,DEST_NAME,STATUS,BINDING from V$ARCHIVE_DEST;` ... vypíše seznam a stav všech archivů  
`select RECID,STAMP,NAME,DEST_ID from V$ARCHIVED_LOG;` ... ukáže lokace archivů  
`select * from V$ARCHIVE_PROCESSES;` ... přehled archivačních procesů  
`select * from SYS.V$LOG;` ... seznam REDO logů, kde je vidět, co je potřeba zaarchivovat  
`select * from V$BACKUP_REDOLOG;` ... informace o zálohách v archivech  

### Undo log

Undo tabulkový prostor slouží na ukládání undo logů. Uchovávají se tam informace, které se mění v datových souborech při vykonávání operací s daty  

`ALTER SYSTEM SET UNDO_RETENTION=2400;` ... změní UNDO_RETENTION - min. čas, po který se uchovávají data při změnách způsobených operacemi s daty  
`ALTER SYSTEM SET UNDO_TABLESPACE=undotbs2;` ... změní tabulkový prostor pro UNDO logy  
`ALTER SYSTEM SET UNDO_TABLESPACE='';` ... vypne současný tabulkový prostor z užívání  
`ALTER TABLESPACE undotbs2 RETENTION NOGUARANTEE;` ... změní garantování zpětných logů na vypnuto  
`CREATE UNDO TABLESPACE undotbs2 RETENTION GUARANTEE;` ... vytvoří Undo TS undotbs2, který garantuje undo proceduru pro datové operace. Pokud operace nemůže již zapisovat do undo, tak se stornuje  
`SELECT TUNED_UNDORETENTION FROM V$UNDOSTAT;` ... ukáže hodnotu UNDO_RETENTION  
`SELECT RETENTION FROM DBA_TABLESPACES;` ... ukáže u undo tabulek hodnotu, zda je nastaveno GUARANTEE, NOGUARANTEE nebo NOT APPLY  
`select * from V$UNDOSTAT;` ... obsahuje informace pro monitorování a ladění Undo prostoru  
`select * from V$ROLLSTAT;` ... pro automatický Undo management, informace o chování undo segmentů v undo TS  

`select * from V$TRANSACTION;` ... informace o Undo segmentech  
`select * from DBA_UNDO_EXTENTS;` ... ukáže status a velikost všech extentů Undo TS  
`select * from WRH$_UNDOSTAT;` ... ukáže statistický snapshot V$UNDOSTAT  
`select * from WRH$_ROLLSTAT;` ... ukáže statistický snapshot V$ROLLSTAT  
`select TO_CHAR(BEGIN_TIME,'MM/DD/YYYY HH24:MI:SS') BEGIN_TIME, TO_CHAR(END_TIME,'MM/DD/YYYY HH24:MI:SS') END_TIME, UNDOTSN, UNDOBLKS, TXNCOUNT, MAXCONCURRENCY as "MAXCON" FROM v$UNDOSTAT WHERE rownum <= 144;` ... ukáže statistiky užívání undo  
`UNDO_POOL` ... kvóty pro UNDO prostor pro jednotlivé uživatele  

==odhad velikosti Undo TS==

```sql
DECLARE
  tid NUMBER;
  tname VARCHAR2(30);
  oid NUMBER;
  BEGIN
  DBMS_ADVISOR.CREATE_TASK('Undo Advisor', tid, tname, 'Undo Advisor Task');
  DBMS_ADVISOR.CREATE_OBJECT(tname, 'UNDO_TBS', null, null, null, 'null', oid);
  DBMS_ADVISOR.SET_TASK_PARAMETER(tname, 'TARGET_OBJECTS', oid);
  DBMS_ADVISOR.SET_TASK_PARAMETER(tname, 'START_SNAPSHOT', 1);
  DBMS_ADVISOR.SET_TASK_PARAMETER(tname, 'END_SNAPSHOT', 2);
  DBMS_ADVISOR.execute_task(tname);
  end;
```

Výstup lze vidět v DBA_ADVISOR_*, nebo v Automatic Database Diagnostic Monitor v Enterprise Manageru. Velikost Undo TS se doporučuje: UndoSpace_bloky = Undo_retention * Undo_blocks_per_second + overhead.

#### Balíček Flashback

`DBMS_FLASHBACK` ... balíček na vracení změn při omylem spuštěných příkazech či při vývoji  
`FLASHBACK TABLE` ... umožní uživatelům obnovit tabulku do předchozího časového bodu  

==Přechod na automatický undo management==

```sql
DECLARE
  utbsiz_in_MB NUMBER;
BEGIN
  utbsiz_in_MB := DBMS_UNDO_ADV.RBU_MIGRATION;
end;
```

## Objekty v databázích

### Uživatelé

Základní uživatelé: SYS (pwd: CHANGE_ON_INSTALL), SYSTEM (pwd: MANAGER)

`alter user user quota unlimited on users;`  
`ALTER USER "BENR" IDENTIFIED BY "passwd";` ... změní heslo uživatele BENR  
`CREATE USER obchod IDENTIFIED BY heslo;` ... vytvoří uživatele obchod s heslem heslo  
`create user ibm02wrd profile default identified by passwd default tablespace users temporary tablespace temp account unlock;`  
`SELECT * FROM V$PWFILE_USERS` ... ukáže, kteří uživatelé mají SYSDBA a SYSOPER práva v souboru s hesly  
`GRANT SYSDBA to user;` ... přidá práva SYSDBA uživateli user  
`GRANT connect, resource TO obchod;` ... přidá práva na připojení a práci s tabulkami pro uživatele obchod  
`REVOKE CONNECT FROM user;` ... odebere práva CONNECT uživateli user  
`orapwd file=hesla.pwd password=HESLO entries=30` ... vytvoří soubor s hesly hesla.pwd na 30 záznamů. Heslo pro uživatele SYS je HESLO (nastavuje se ještě parametr REMOTE_LOGIN_PASSWORDFILE v init.ora)  
`REMOTE_LOGIN_PASSWORDFILE` ... nastavení souboru s hesly v init.ora  

`select USERNAME,ACCOUNT_STATUS from dba_users where USERNAME like 'RMAN%';` ... vylistuje uživatele RMAN* a jejich status  
`select * from all_users;` ... výpis všech uživatelů  
`select * from DBA_ROLES;` ... vylistuje seznam rolí  
`select * from DBA_ROLE_PRIVS;` ... vylistuje seznam oprávnění  

### Tabulky - Table

`SELECT table_name FROM user_tables;` ... seznam tabulek  
`CREATE TABLE test (name VARCHAR(20));` ... vytvoří tabulku test s jedním sloupcem  
`create table sales (invoice_no NUMBER, s_y INT NOT NULL, s_m INT NOT NULL, s_d INT NOT NULL) PARTITION BY RANGE (s_y, s_m, s_d) (partition jan04 values less than (2004, 2, 1), partition feb04 values less than (2004, 3, 1));` ... vytvoří tabulku, která je spojením více tabulek. Používá se například ve skladišti (warehouse) dat  
`ALTER TABLE sales ADD PARTITION mar04 VALUES LESS THAN (2004,4,1);` ... přidá další část tabulky do skladiště dat  

`alter table sales EXCHANGE PARTITION mar04 WITH TABLE sales_march_2004 INCLUDING INDEXES;` ... přepíše data z tabulky sales_march_2004 do oddílu mar04  
`alter table sales DROP PARTITION jan04;` ... zruší část tabulky jan04  
`CREATE INDEX sales_index ON sales(invoice_no) LOCAL;` ... vytvoří index pro tabulku sales  

### Náhledy - View

`CREATE VIEW cz_firmy AS SELECT id, zakaznik FROM firmy WHERE zemeid='CZ';` ... vytvoří náhled cz_firmy z tabulky firmy, vybírá jen některé řádky a sloupce  
`SELECT * FROM cz_firmy;` ... Oracle toto přeloží jako: SELECT * FROM (select id, zakaznik from firmy WHERE zemeid='CZ')  

### Oracle procesy

`ALTER SYSTEM SET SHARED_SERVERS = 3` ... nastaví minimální počet sdílených procesů na 3  
`ALTER SYSTEM SET MAX_SHARED_SERVERS = 100` ... nastaví maximální počet sdílených procesů na 100, měl by být menší než inicializační parametr PROCESSES  
`ALTER SYSTEM SET SHARED_SERVER_SESSIONS` ... celkový součet sessions, které mohou jít současně. Omezené inicializačním parametrem SESSIONS  
`ALTER SYSTEM SET DISPATCHERS = '(PROT=tcp)(DISP=2)', '(PROT=tcps)(DISP=2)'` ... nastavení/změna počtu dispatcherů  
`ALTER SYSTEM SET DISPATCHERS = '(INDEX=0)(DISP=3)', '(INDEX=1)(DISP=1)'` ... nastavení/změna počtu dispatcherů  
`ALTER SYSTEM SET MAX_DISPATCHERS` ... max. počet dispatcherů. Do verze včetně 10 se nepoužívá  
`ALTER SYSTEM SET CIRCUITS` ... celkový počet virtuálních okruhů v paměti ???  
`SELECT * FROM V$DISPATCHER;`  
`SELECT * FROM V$DISPATCHER_CONFIG;`  

`SELECT * FROM V$DISPATCHER_QUEUE;`  
`SELECT * FROM V$QUEUE;`  
`SELECT * FROM V$SHARED_SERVER;`  
`SELECT * FROM V$CIRCUIT;`  
`SELECT * FROM V$SHARED_SERVER_MONITOR;`  
`SELECT * FROM V$SGA;`  
`SELECT * FROM V$SGASTAT;`  
`SELECT * FROM V$SHARED_POOL_RESERVED;`  

### Oracle zámky / locks

`select * from V$LOCK;` ... seznam zamknutých zámků  
`select * from DBA_BLOCKERS;` ... seznam procesů, které blokují objekty, na které ostatní procesy čekají  
`select * from DBA_WAITERS;` ... seznam procesů, které čekají na zamknuté objekty  
`select * from DBA_DDL_LOCKS;` ... seznam DDL zámků  
`select * from DBA_LOCKS;` ... seznam zámků  
`select * from DBA_LOCK_INTERNAL;`  
`select * from V$LOCKED_OBJECT;` ... seznam zamknutých objektů  

## Zálohování a obnova databází

### Spuštění RMAN - Recovery MANager

`echo $ORACLE_SID` ... kontrola, zda je nastaven SID instance  
[`rman`](http://ss64.com/ora/rman.html) ... nastartuje RMAN, nepřipojí se do žádné databáze  
`rman @/dir/příkazy.txt` ... spustí RMAN a vykoná příkazy v souboru příkazy.txt  
`rman TARGET SYS/pwd@target_str` ... spustí RMAN a připojí se do databáze  

`rman TARGET SYS/pwd@target_str LOG $ORACLE_HOME/dbs/log/my_log.log APPEND` ... spustí RMAN, připojí se do DB a exportuje logy do souboru  
`rman TARGET SYS/pwd@target_str CATALOG cat_usr/pwd@cat_str` ... spustí RMAN, připojí se do DB a obnoví katalog

```txt
cat backup_full.rman
run {
   allocate channel d1 type disk;
   backup full database format '/export/rman/rman_%n_%T_%s_%p.bus';
}
```

`rman nocatalog target / cmdfile='backup_full.rman' log='/export/rman/rman.log'` ... spustí RMAN dávkový soubor

### Ovládání RMAN

`RMAN> @/my_dir/my_command_file.txt` ... spustí příkazy ze souboru  
`RMAN> backup database;` ... nejjednodušší zálohování databáze  
`RMAN> list backup;` ... vylistování backupů  

`RMAN> list backup summary;` ... statistiky backupů  
`RMAN> restore datafile '/oradata/system.dbf';` ... obnovení ze zálohy  
`RMAN> recover datafile '/oradata/system.dbf';` ... obnovení ze zálohy  
`RMAN> startup force nomount;` ... nastartuje instanci, ale nemountuje databázi  
`RMAN> CONVERT TABLESPACE tblspc1,tblspc2 TO PLATFORM 'Microsoft Windows NT' FORMAT '/temp/%U';` ... zkonvertuje tabulkový prostor do formátu Windows NT  
`RMAN> CONVERT DATAFILE '/oradata/d1.dbf', '/oradata/d2.dbf' TO PLATFORM="Solaris(tm) OE (32-bit)" FROM PLATFORM="HP TRu64 UNIX" DBFILE_NAME_CONVERT "/oradata/", "/oradatasun" PARALLELISM=5;` ... konvertuje datové soubory  

### DUMP

EXPORT:

```bash
# mkdir /export/oracle_exports
# chown oracle:dba /export/oracle_exports
create or replace directory exportdir as '/export/oracle_exports';
grant read, write on directory exportdir to system;
$ expdp system/passwd FULL=y DUMPFILE=exportdir:Oracle-Oct11-fullexp.dmp LOGFILE=exportdir:Oracle-Oct11-fullexp.log
```

`$ expdp system/passwd DUMPFILE=expdat.dmp DIRECTORY=dpump_dir TRANSPORT_TABLESPACES=tblspc1,tblspc2` ... exportuje data pro přenos tabulkových prostorů mezi databázemi. Exp.dump je potřebný i spolu s datovými soubory pro import do jiné DB. Tabulkové prostory musí být v read only módu, když se dělá dump.  
IMPORT:

```sql
startup
create or replace directory dump_dir as '/u01/app/oracle/DUMPS';
$ impdp system/passwd FULL=y DIRECTORY=dump_dir DUMPFILE=Oracle-Oct11-fullexp.dmp LOGFILE=Oracle-Oct11-import.log
```

`$ impdp system/passwd DUMPFILE=expdat.dmp DIRECTORY=dpump_dir TRANSPORT_DATAFILES=/oradata/d1.dbf,/oradata/d2.dbf REMAP_SCHEMA=orgiser1:newuser1 REMAP_SCHEMA=orgiser2:newuser2` ... naimportuje přenesené tabulkové prostory  

### Kopírování souborů pomocí Oracle DBMS_FILE_TRANSFER

`CREATE DIRECTORY SOURCE_DIR AS '/usr/adim/source';` ... nastavení proměnné pro zdroj  
`CREATE DIRECTORY DEST_DIR AS '/usr/adim/destination';` ... nastavení proměnné pro cíl  

`GRANT EXECUTE ON DBMS_FILE_TRANSFER TO strmadmin;` ... nastavení práva transferu pro uživatele strmadmin  
`GRANT READ ON DIRECTORY source_dir TO strmadmin;` ... nastavení práva čtení pro uživatele strmadmin  
`GRANT WRITE ON DIRECTORY dest_dir TO strmadmin;` ... nastavení práva zápisu pro uživatele strmadmin  
`CONNECT strmadmin/strmadminpwd;` ... připojení pod uživatelem  
`BEGIN DBMS_FILE_TRANSFER.COPY_FILE(source_directory_object => 'SOURCE_DIR', source_file_name => 'db1.dbf', destination_directory_object => 'DEST_DIR', destination_file_name => 'db1_copy.dbf'); END;` ... kopírování souboru  
`BEGIN DBMS_FILE_TRANSFER.COPY_FILE@DB(source_directory_object => 'SOURCE_DIR', source_file_name => 'db1.dbf', destination_directory_object => 'DEST_DIR', destination_file_name => 'db1_copy.dbf'); END;` ... kopírování souboru na vzdálené DB  
`DBMS_FILE_TRANSFER.PUT_FILE@DB1` ... přenos na jiný server  
`DBMS_FILE_TRANSFER.GET_FILE@DB1` ... přenos z jiného serveru  

### SQL*Loader - Import dat ze souboru

SQL*Loader načítá data ze souboru do Oracle tabulek. Je to velmi rychlá cesta, jak načíst data do tabulek.

```sql
create table sys_log_tbl (timestamp date, hostname varchar2(12), message varchar2(1024) );
$ cat syslog.ctl 
-- SQL*Loader Control File for Syslog
-- Oct  5 11:28:33 vixen su: [ID 810491 auth.crit]....
-- Oct  5 11:29:06 vixen last message repeated 4 times
-- 1-----  -0----| |--0| |--------------->
-- 1----------->15 17-21 23--->1024
LOAD DATA
INFILE 'messages.0'
APPEND
INTO TABLE sys_log_tbl
(timestamp      POSITION(01:15) DATE "Mon DD HH24:MI:SS",
 hostname       POSITION(17:21) CHAR,
 message        POSITION(23:1024) CHAR
)
$ sqlldr USERID=ben/passwd CONTROL=syslog.ctl LOG=syslog.log 
```
