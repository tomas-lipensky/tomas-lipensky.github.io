---
title: MySQL/MariaDB
---

MariaDB je komunitní verze MySQL, která vznikla po převzetí projektu MySQL firmou Oracle. Zachovává si příkazovou kompatibilitu.

## Externí odkazy

[Tutorial na linuxsoft](http://www.linuxsoft.cz/article.php?id_article=298)  
Pozor na [SQL injection](http://en.wikipedia.org/wiki/SQL_injection)  
[Zmanda](http://zmanda.com/backup-mysql.html) - zálohování MySQL  
[http://www.w3schools.com/sql/default.asp](http://www.w3schools.com/sql/default.asp) ... SQL na w3schools

## Připojení se do databáze a její status

mysql -u root -pheslo ... vstup do databáze  
\u mysql ... vstup do DB

show engines ... ukáže seznam engineů. Např. NDBCLUSTER pro clustering

## Databáze

create database DB; ... vytvoří datavází DB  
show databases; ... ukáže seznam databází  
use DB; ... nastaví, že se bude momentálně pracovat s databází DB  
drop database DB; ... smaže databázi DB

## Tabulky

Definice sloupců v tabulce je : NÁZEV_SLOUPCE PROMĚNNÁ VLASTNOSTI, kde:  
PROMĚNNÁ může být: INT, VARCHAR(10), TIMESTAMP, TIME, DATE  
VLASTNOST může být: NOT NULL, UNIQUE, PRIMARY KEY, FOREIGN KEY, CHECK (ID>1000) - podmínka, DEFAULT 'Brno' - specifikuje výchozí hodnotu

show tables; ... ukáže tabulky  
ALTER TABLE aaa ADD INDEX (status, typ, vytvořeno) ... vytvoření indexu pro rychlejší hledání  
ALTER TABLE changes ADD (CREATED DATE DEFAULT GETDATE()); ... přidá sloupec CREATED do tabulky s aktuálním datem  
ALTER TABLE changes ADD CONSTRAINT ChangeID UNIQUE (Type,Id) ... přidá sloupec Change, který se skládá z hodnoty Type a Id, např. CH1234  
CREATE TABLE CHANGES (ID int NOT NULL, TICKET VARCHAR(10), CREATED TIMESTAMP, UNIQUE (ID) ); ... vytvoření tabulky  
CREATE TABLE WO_BACKUP like ipc.WO; ... zkopírování definice tabulky;

## Záznamy v tabulce

delete from CHANGES where TICKET="aaa"; ... smaže záznamy z tabulky  
insert into CHANGES (TICKET,CREATED) VALUES("BBB", "2014/01/15 20:00:00"); ... vloží záznam do tabulky  
insert into T2 select (MĚSTO,JMÉNO) from T1; ... přidá do sloupců MĚSTO,JMÉNO v tabulce T2 záznamy z T1  
update CHANGES set CREATED="2009/01/14 20:00:00" where TICKET="CH50034486" ... změní záznam CREATED u záznamu, kde ticket odpovídá danému řetězci;  
select * from tabulka1 ... vylistuje vše z tabulky  
select ID,NUMBER from TABULKA where NUMBER is NULL and ID like "ID_[012]%"; ... zobrazí hodnoty ID a NUMBER, kde NUMBER není definováno a ID začíná na "ID, pak jakýkoli znak, pak číslo 0-2 a potom cokoliv. [^abc] je jakýkoli znak kromě abc."  
select DATE,MĚSTO from TABULKA where MĚSTO in ('Brno','Praha') or DATE between #07/04/1996# AND #07/09/1996# ... jiné typy podmínek  
select JMÉNO,PŘÍJMENÍ from TABULKA order by PŘÍJMENÍ,JMÉNO desc; ... zobrazí setřídené záznamy JMÉNO a PŘÍJMENÍ v klesajícím pořadí, třídění podle PŘÍJMENÍ a pak JMÉNO  
select distinct MĚSTO from TABULKA; ... zobrazí všechny unikátní záznamy ve sloupci MĚSTO z tabulky TABULKA  
select JMÉNO from TABULKA limit 10; ... zobrazí prvních 10 záznamů JMÉNO z tabulky  
select JMÉNO_ZÁKAZNÍKA as ZÁKAZNÍK from TABULKA; ... zobrazí sloupec JMÉNO_ZÁKAZNÍKA a zobrazí hlavičku "ZÁKAZNÍK"  
select T1.JMÉNO,T1.PŘÍJMENÍ,T2.BYDLIŠTĚ from LIDÉ as T1, ADRESÁŘ as T2 where T1.ID=T2.ID; ... použití aliasu pro tabulky pro lepší zobrazení záznamů z více tabulek  
select T1.JMÉNO,T2.ČÍSLO from T1 full outer join T2 on T2.ID=T1.ID; ... zobrazí jen ta JMÉNA a ČÍSLA, kde ID v T1 a T2 se shodují (všechny hodnoty ID v T1 a T2). Další možnosti LEFT JOIN (všechny hodnoty z levé tabulky), RIGHT JOIN, INNER JOIN - průnik  
select MĚSTO from T1 union select MĚSTO from T2; ... vylistuje všechna města (neduplicitní) z T1 a T2. UNION ALL = i duplikátní

## Uživatelé, Práva

select * from mysql.user;  
GRANT ALL WITH GRANT OPTION ON *.* TO user1@'%' IDENTIFIED BY 'tajné';  ... (vytvoří a) dá uživateli user1, který se může připojit odkudkoli práva na všechny příkazy i grant  
GRANT INSERT,SELECT,UPDATE,DELETE,CREATE,DROP ON db1.* TO user2@'localhost' IDENTIFIED BY 'tajné'; ... dá práva uživateli user2 na vypsané příkazy na všechny tabulky databáze db1, který se připojuje z localhostu  
REVOKE DROP,DELETE ON db1 FROM user2; ... odebere uživateli user2 práva na DROP a DELETE  
SET PASSWORD FOR 'user1'@'localhost' = PASSWORD('heslo'); ... nastaví uživateli user1 heslo heslo

## Parametry, optimalizace

[mysqld] query_cache_size=32M ... vyrovnávací paměť pro query dotazy  
log-slow-queries = /var/log/slow_query.log ... logování pomalých dotazů  
long_query_time = 5 ... definice toho, co je pomalý dotaz (delší jak 5 sekund)

## Zálaha a obnova ze zálohy

mysqldump -u uživatel -pheslo db1 db2 > backup.sql ... zálaha databází db1 a db2 do souboru backup.sql  
mysqldump -u root -pheslo --all-databases > alldb.sql ... zálaha všech databází do txt souboru alldb.sql  
mysql -u root -pheslo db1 < db1.sql ... obnova ze zálohy backup databáze db1  
mysqlimport -u root -pheslo db1 db1.sql ... obnova existující databáze  
[Zmanda](mysql-zmanda.html) backup

## Clustering - NDB (Network DataBase)

Architektura Master - Master, kruhy, kde kazdy je Master i slave. Vyhoda - rychlost pri cteni, synchroni data. Nevyhoda - pomalejsi zapis, zavisi na konektivite mezi nodama. CREATE, ALTER tabulky lockuje tabulku lokalne, pak teprve distribuuje. NDB brani uzivani savepointu a vraceni se v case.

my.cnf:

```sql
[mysqld]
server-id=1 # unikatni cislo pro kazdy node
auto_increment_offset=1
auto_increment_increment=3 # cislo - min. pocet nodu
```

dalsi moznosti:  
log_slave_updates ... loguje updaty tabulek z mastra do vlastniho logu -> muze slouzit zaroven jako master i slave  
slave_exec_mode=IDEMPOTENT ... Umoznuje, ze slave replikace pojede i kdyz budou nejake chyby. Vyhoda - cluster jede, nevyhoda - muzou se desynchronizovat data  

Po konfiguraci kazdeho nodu se musí nastavit prava, aby nody clusteru mely k sobe pristup. Ukazka pro 3 nody:

```sql
A: GRANT REPLICATION CLIENT, REPLICATION SLAVE, SELECT, FILE, PROCESS, SUPER RELOAD ON *.* TO 'replication'@'%s' identified by 'replpass';
A: flush privileges;
A: change master to  MASTER_HOST="serverB.examble.com", MASTER_USER="replication", MASTER_PASSWORD='replpass';
A: start slave;
B: GRANT REPLICATION CLIENT, REPLICATION SLAVE, SELECT, FILE, PROCESS, SUPER RELOAD ON *.* TO 'replication'@'%s' identified by 'replpass';
B: flush privileges;
B: change master to  MASTER_HOST="serverB.examble.com", MASTER_USER="replication", MASTER_PASSWORD='replpass';
B: start slave;
C: GRANT REPLICATION CLIENT, REPLICATION SLAVE, SELECT, FILE, PROCESS, SUPER RELOAD ON *.* TO 'replication'@'%s' identified by 'replpass';
C: flush privileges;
C: change master to  MASTER_HOST="serverB.examble.com", MASTER_USER="replication", MASTER_PASSWORD='replpass';
C: start slave;
```

## Management node pro NDB

Je to node, ktery provadi konfirgraci a management clusteru. Osvedceny postup je mit kazdy node na jinem serveru

my.cnf na management nodu:

```
[ndb_mgm]
ndb-connectistring=manage.example.com:1186
[ndb_mgmd]
config-file=/etc/config.ini
[ndbd]
ndb-connectstring=manage.example.com:1186
[mysqld]
ndbcluste # zapne cluster
nsb-force-send=1 # okamzite zasilani bufferu
ndb-index-stat-enable=1 # Optimalizuje dotazy s NDB index statistikou
engine-condition-pushdown=1
[mysql_cluste]
ndb-connectstring=manage.example.com:1186
```

a /etc/config.ini:

```sql
[ndb_mgmd default]
DataDir=/var/lib/mymsqk-cluster #lokace dat management nodu
[ndb-mgmd]
HostName=manage.example.com
[mdbd default]
NoOfReplicas=2 #2 data nody
[ndbd]
HostName=datanode.example.com
[mysqld]
HostName=datanode.example.com
DataDir=/var/mysql
```
