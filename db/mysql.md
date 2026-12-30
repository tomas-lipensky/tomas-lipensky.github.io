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

`mysql -u root -pheslo` ... vstup do databáze  
`\u mysql` ... vstup do DB

`show engines` ... ukáže seznam engineů. Např. NDBCLUSTER pro clustering

## Databáze

`create database DB;` ... vytvoří databázi DB  
`show databases;` ... ukáže seznam databází  
`use DB;` ... nastaví, že se bude momentálně pracovat s databází DB  
`drop database DB;` ... smaže databázi DB

## Tabulky

Definice sloupců v tabulce je: NÁZEV_SLOUPCE PROMĚNNÁ VLASTNOSTI, kde:  
PROMĚNNÁ může být: INT, VARCHAR(10), TIMESTAMP, TIME, DATE  
VLASTNOST může být: NOT NULL, UNIQUE, PRIMARY KEY, FOREIGN KEY, CHECK (ID>1000) - podmínka, DEFAULT 'Brno' - specifikuje výchozí hodnotu

`show tables;` ... ukáže tabulky  
`ALTER TABLE aaa ADD INDEX (status, typ, vytvořeno)` ... vytvoření indexu pro rychlejší hledání  
`ALTER TABLE changes ADD (CREATED DATE DEFAULT GETDATE());` ... přidá sloupec CREATED do tabulky s aktuálním datem  
`ALTER TABLE changes ADD CONSTRAINT ChangeID UNIQUE (Type,Id)` ... přidá omezení ChangeID, které se skládá z hodnoty Type a Id, např. CH1234  
`CREATE TABLE CHANGES (ID int NOT NULL, TICKET VARCHAR(10), CREATED TIMESTAMP, UNIQUE (ID) );` ... vytvoření tabulky  
`CREATE TABLE WO_BACKUP like ipc.WO;` ... zkopírování definice tabulky;

## Záznamy v tabulce

`delete from CHANGES where TICKET="aaa";` ... smaže záznamy z tabulky  
`insert into CHANGES (TICKET,CREATED) VALUES("BBB", "2014/01/15 20:00:00");` ... vloží záznam do tabulky  
`insert into T2 select (MĚSTO,JMÉNO) from T1;` ... přidá do sloupců MĚSTO,JMÉNO v tabulce T2 záznamy z T1  
`update CHANGES set CREATED="2009/01/14 20:00:00" where TICKET="CH50034486"` ... změní hodnotu CREATED u záznamu, kde ticket odpovídá danému řetězci  
`select * from tabulka1` ... vylistuje vše z tabulky  
`select ID,NUMBER from TABULKA where NUMBER is NULL and ID like "ID_[012]%";` ... zobrazí hodnoty ID a NUMBER, kde NUMBER není definováno a ID začíná na "ID, pak jakýkoli znak, pak číslo 0-2 a potom cokoliv. [^abc] je jakýkoli znak kromě abc."  
`select DATE,MĚSTO from TABULKA where MĚSTO in ('Brno','Praha') or DATE between #07/04/1996# AND #07/09/1996#` ... jiné typy podmínek  
`select JMÉNO,PŘÍJMENÍ from TABULKA order by PŘÍJMENÍ,JMÉNO desc;` ... zobrazí setříděné záznamy JMÉNO a PŘÍJMENÍ v klesajícím pořadí, třídění podle PŘÍJMENÍ a pak JMÉNO  
`select distinct MĚSTO from TABULKA;` ... zobrazí všechny unikátní záznamy ve sloupci MĚSTO z tabulky TABULKA  
`select JMÉNO from TABULKA limit 10;` ... zobrazí prvních 10 záznamů JMÉNO z tabulky  
`select JMÉNO_ZÁKAZNÍKA as ZÁKAZNÍK from TABULKA;` ... zobrazí sloupec JMÉNO_ZÁKAZNÍKA a zobrazí hlavičku "ZÁKAZNÍK"  
`select T1.JMÉNO,T1.PŘÍJMENÍ,T2.BYDLIŠTĚ from LIDÉ as T1, ADRESÁŘ as T2 where T1.ID=T2.ID;` ... použití aliasu pro tabulky pro lepší zobrazení záznamů z více tabulek  
`select T1.JMÉNO,T2.ČÍSLO from T1 full outer join T2 on T2.ID=T1.ID;` ... zobrazí jen ta JMÉNA a ČÍSLA, kde ID v T1 a T2 se shodují (všechny hodnoty ID v T1 a T2). Další možnosti LEFT JOIN (všechny hodnoty z levé tabulky), RIGHT JOIN, INNER JOIN - průnik  
`select MĚSTO from T1 union select MĚSTO from T2;` ... vylistuje všechna města (neduplicitní) z T1 a T2. UNION ALL = i duplicitní

## Uživatelé, Práva

select * from mysql.user;  
`GRANT ALL WITH GRANT OPTION ON *.* TO user1@'%' IDENTIFIED BY 'tajné';` ... (vytvoří a) dá uživateli user1, který se může připojit odkudkoli, práva na všechny příkazy i grant  
`GRANT INSERT,SELECT,UPDATE,DELETE,CREATE,DROP ON db1.* TO user2@'localhost' IDENTIFIED BY 'tajné';` ... dá práva uživateli user2 na vypsané příkazy na všechny tabulky databáze db1, který se připojuje z localhostu  
`REVOKE DROP,DELETE ON db1 FROM user2;` ... odebere uživateli user2 práva na DROP a DELETE  
`SET PASSWORD FOR 'user1'@'localhost' = PASSWORD('heslo');` ... nastaví uživateli user1 heslo heslo

## Parametry, optimalizace

`[mysqld] query_cache_size=32M` ... vyrovnávací paměť pro query dotazy  
`log-slow-queries = /var/log/slow_query.log` ... logování pomalých dotazů  
`long_query_time = 5` ... definice toho, co je pomalý dotaz (delší než 5 sekund)

## Záloha a obnova ze zálohy

`mysqldump -u uživatel -pheslo db1 db2 > backup.sql` ... záloha databází db1 a db2 do souboru backup.sql  
`mysqldump -u root -pheslo --all-databases > alldb.sql` ... záloha všech databází do txt souboru alldb.sql  
`mysql -u root -pheslo db1 < db1.sql` ... obnova databáze db1 ze zálohy  
`mysqlimport -u root -pheslo db1 db1.sql` ... obnova existující databáze  
[Zmanda](mysql-zmanda.html) backup

## Clustering - NDB (Network DataBase)

Architektura Master - Master, kruhy, kde každý je Master i slave. Výhoda - rychlost při čtení, synchronní data. Nevýhoda - pomalejší zápis, závisí na konektivitě mezi nody. CREATE, ALTER tabulky lockuje tabulku lokálně, pak teprve distribuuje. NDB brání užívání savepointů a vracení se v čase.

my.cnf:

```sql
[mysqld]
server-id=1 # unikátní číslo pro každý node
auto_increment_offset=1
auto_increment_increment=3 # číslo - min. počet nodů
```

další možnosti:  
`log_slave_updates` ... loguje updaty tabulek z masteru do vlastního logu -> může sloužit zároveň jako master i slave  
`slave_exec_mode=IDEMPOTENT` ... Umožňuje, že slave replikace pojede i když budou nějaké chyby. Výhoda - cluster jede, nevýhoda - můžou se desynchronizovat data  

Po konfiguraci každého nodu se musí nastavit práva, aby nody clusteru měly k sobě přístup. Ukázka pro 3 nody:

```sql
A: GRANT REPLICATION CLIENT, REPLICATION SLAVE, SELECT, FILE, PROCESS, SUPER, RELOAD ON *.* TO 'replication'@'%' identified by 'replpass';
A: flush privileges;
A: change master to MASTER_HOST="serverB.example.com", MASTER_USER="replication", MASTER_PASSWORD='replpass';
A: start slave;
B: GRANT REPLICATION CLIENT, REPLICATION SLAVE, SELECT, FILE, PROCESS, SUPER, RELOAD ON *.* TO 'replication'@'%' identified by 'replpass';
B: flush privileges;
B: change master to MASTER_HOST="serverB.example.com", MASTER_USER="replication", MASTER_PASSWORD='replpass';
B: start slave;
C: GRANT REPLICATION CLIENT, REPLICATION SLAVE, SELECT, FILE, PROCESS, SUPER, RELOAD ON *.* TO 'replication'@'%' identified by 'replpass';
C: flush privileges;
C: change master to MASTER_HOST="serverB.example.com", MASTER_USER="replication", MASTER_PASSWORD='replpass';
C: start slave;
```

## Management node pro NDB

Je to node, který provádí konfiguraci a management clusteru. Osvědčený postup je mít každý node na jiném serveru

my.cnf na management nodu:

```conf
[ndb_mgm]
ndb-connectstring=manage.example.com:1186
[ndb_mgmd]
config-file=/etc/config.ini
[ndbd]
ndb-connectstring=manage.example.com:1186
[mysqld]
ndbcluster # zapne cluster
ndb-force-send=1 # okamžité zasílání bufferu
ndb-index-stat-enable=1 # Optimalizuje dotazy s NDB index statistikou
engine-condition-pushdown=1
[mysql_cluster]
ndb-connectstring=manage.example.com:1186
```

a /etc/config.ini:

```sql
[ndb_mgmd default]
DataDir=/var/lib/mysql-cluster #lokace dat management nodu
[ndb_mgmd]
HostName=manage.example.com
[ndbd default]
NoOfReplicas=2 #2 datové nody
[ndbd]
HostName=datanode.example.com
[mysqld]
HostName=datanode.example.com
DataDir=/var/mysql
```
