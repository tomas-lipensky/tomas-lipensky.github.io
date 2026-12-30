---
title: Teradata
---

## Odkazy

[Viewpoint](http://developer.teradata.com/viewpoint) - webová aplikace na sledování a správu Teradata databáze  

## Start/stop

## Příkazy z příkazové řádky

## PDE

PDE - Parallel Database Extension - aplikační vrstva na OS (SUSE Linux), která provozuje databázi  
AMP - Access Module Processor - proces, který spolu s dalšími AMPy provádí SQL dotazy, nebo jejich části. Několik (i tisíc) AMPů zpracovává paralelně 1 SQL dotaz  
PE - Parsing Engine - přijímá a optimalizuje SQL dotazy, potom dispatchuje výsledek AMPům  
BYNET - BanYan NETwork - síťová vrstva (která působí i jako aplikační na spojování AMP výsledků) na propojení PE s AMP

## SQL

`SELECT USER, DATABASE, CURRENT_TIME, CURRENT_DATE, SESSION, PROFILE, ROLE;` ... ukáže info o aktuálním uživateli a session  
`HELP 'sql';` ... reference příkazů  
`HELP 'sql grant';` ... info k příkazu sql grant  
`HELP DATABASE student102;` ... ukáže databázi student102  
`HELP TABLE student102.employee;` ... ukáže tabulku student102.employee  
`SHOW TABLE student102.employee;` ... ukáže definici tabulky student102.employee  
`CREATE USER student102_a AS PERM 2e6 PASSWORD=heslo102;`  
`CREATE DATABASE student102_a1 FROM student102_a AS PERM 1e6;`  
`GIVE student102_a1 TO student102_b;`  
`DROP DATABASE student102_a1;`  

## Utility

### BTeq

Podporuje TQL (Teradata Query Language). Používá nativní Teradata driver, na rozdíl od TD studia apod. (odbc, jdbc)

`.connect 1.2.3.4`  
`retrieve employee.*`  
`explain select * from employee`  

`pdestate`  
`/etc/init.d/tpa restart` ... restart Trusted Parallel Application - PDE  
`xdbw` - supervisor window -> help -> get config -> restart tpa ... nebo pomocí Viewpoint  
`tail -f25 /var/log/messages` ... když TPA nenastartuje

```sql
HELP 'HELP';

CREATE DATABASE student102_a1 FROM student102_a AS PERM=1e6;
GIVE student102_a1 TO student102_b;
DROP DATABASE student102_a1;

REPLACE MACRO student102.MyDiskSpace
AS
(
  SELECT
    USER    (CHAR(15))
   ,PROFILE (CHAR(15))
   ,SUM(currentperm) / 1000000 (DECIMAL(8,2)) AS "MB Usr//CurPerm"
   ,SUM(maxperm) / 1000000  (DECIMAL(8,2)) AS "MB Usr//Perm"
   ,"MB Usr//Perm" - "MB Usr//CurPerm"  (DECIMAL(8,2)) AS "MB Perm//available"
   ,SUM(maxspool) / 1000000   (DECIMAL(8,2)) AS "MB Usr//Spool"
   ,SUM(maxprofilespool) / 1000000  (DECIMAL(8,2)) AS "MB Prfl//Spool"
   ,SUM(maxtemp) / 1000000  (DECIMAL(8,2)) AS "MB Usr//Temp"
   ,SUM(maxprofiletemp) / 1000000  (DECIMAL(8,2)) AS "MB Prfl//Temp"
   FROM dbc.diskspacev
   WHERE databasename = USER
   ;
)
;

EXEC student102.MyDiskSpace;

CREATE MACRO student112.MyTableSizes
AS
(
  SELECT
     databasename || '.' || tablename (CHAR(40)) AS "Table"
    ,SUM(currentperm) (INTEGER)
   FROM dbc.tablesizev
   WHERE databasename = USER
   GROUP BY 1
   ;
)
;

EXEC  student102.MyTableSizes;

------------ Exercise 3 --------------

CREATE PROFILE STUDENT102_P AS ACCOUNT = '$M0+FACT&S&D&H',
DEFAULT DATABASE = student102,
SPOOL = 50E6,
TEMPORARY = 50E6,
PASSWORD = (EXPIRE = 91, MINCHAR = 6, MAXLOGONATTEMPTS = 3, LOCKEDUSEREXPIRE = 5, REUSE = 365, DIGITS ='R', RESTRICTWORDS = 'Y', SPECCHAR ='P');

SELECT * FROM dbc.profileinfov;

SELECT * FROM dbc.accountinfo WHERE USERNAME='student102_p';

SELECT * FROM dbc.accountinfo WHERE userorprofile='profile';

SELECT * FROM dbc.accountinfo WHERE userorprofile='user' ORDER BY 1;

CREATE USER STUDENT102_C AS PERM=0, PASSWORD =abcd12, PROFILE = student102_p;

DROP PROFILE STUDENT102_P;

------------ Exercise 4 ----------

HELP TABLE employee;

SELECT DISTINCT TYPE(last_name), DEFAULT(salary_amount), FORMAT(salary_amount) FROM employee;

HELP INDEX employee;

SELECT * from DBC.DatabasesV;
SELECT * FROM DBC.DatabasesV WHERE DatabaseName='student102';

SELECT * FROM DBC.dbcinfoV;

SELECT * FROM dbc.childrenv WHERE child='student102';

SELECT * FROM DBC.UsersV;
SELECT * FROM DBC.UsersV WHERE USERNAME LIKE 'student102';

SELECT COUNT(ProtectionType) FROM DBC.DatabasesV WHERE ProtectionType='F';

SELECT COUNT(*) FROM DBC.ColumnsV WHERE DefaultValue IS NOT NULL;

SELECT COUNT(DISTINCT(TABLENAME)) FROM DBC.ColumnsV WHERE DefaultValue IS NOT NULL;
SELECT COUNT(DISTINCT(TABLENAME || '.' || DatabaseName)) FROM DBC.ColumnsV WHERE DefaultValue IS NOT NULL;

SELECT * FROM DBC.IndexConstraintsV;

TCP/1025 ... port DB
xdbw ... na serveru spustí přehled terminálů - 6. terminál je superuser, 5. je system out
cnsterm 1 << fere

SELECT * FROM DBC.SysSecDefaults; ... výchozí bezpečnostní politika

SELECT * FROM dbc.ProfileInfoVX; ... Ukáže aktuální profil info

SELECT PROFILE; ... ukáže profil

SELECT COUNT(*) FROM DBC.LogonoffV WHERE event LIKE 'BAD%' AND LOGDATE > CURRENT_DATE - 10; ... počet špatných přihlášení za posledních 10 dní

SELECT COUNT(*) FROM DBC.SessionInfoV; ... ukáže počet aktuálních připojení

SELECT * FROM DBC.SessionInfoV WHERE USERNAME='sysdba'; ... ukáže počet připojení uživatele sysdba

SELECT * FROM DBC.DBQLRulesV WHERE USERNAME='student102'; ... ukáže pravidla z Query logu pro uživatele student102

SELECT * FROM DBC.QryLogV WHERE USERNAME='student102'; ... Ukáže všechny řádky z query logu pro uživatele

/*
** comment
*/
.errorout stdout;
.run file= logon_student102.bteq;
nebo
.logon 192.168.2.59/student101,teradata101;
.errorlevel 3807 severity 0;
DROP TABLE student101.accounts;
CREATE TABLE student101.accounts AS ap.accounts WITH DATA;
DROP TABLE student101.customer;
CREATE TABLE student101.customer AS ap.accounts WITH DATA;
DROP TABLE student101.trans;
CREATE TABLE student101.trans AS ap.accounts WITH DATA;
SELECT COUNT(*) FROM student101.accounts;
SELECT COUNT(*) FROM student101.customer;
SELECT COUNT(*) FROM student101.trans;
.logoff;
.quit;

LOGON 192.168.2.59/student101,teradata101;
ARCHIVE DATA TABLES (student101.accounts), (student101.trans), (student101.customer), RELEASE LOCK, FILE=myarc;
LOGOFF;

bteq < prepare.bteq > prepare.txt
arcmain < backup.arc > backup.arc

LOGON 192.168.2.59/student102/teradata102;
RESTORE DATA TABLES (), RELEASE LOCK, FILE=myarc;
LOGOFF;

LOGON 192.168.2.59/student102/teradata102;
ANALYZE DATA TABLES *, DISPLAY LONG, FILE=myarc;
LOGOFF;

LOGON 192.168.2.59/student102/teradata102;
RESTORE DATA TABLES (student102.customer_copy) ( FROM (student102.customer) ), RELEASE LOCK, FILE=myarc;
LOGOFF;

Google: Teradata Dieter Noeth - odkazy na internetu, kde radí Dieter Noeth, TD expert
Klaus Stock - školitel
```
