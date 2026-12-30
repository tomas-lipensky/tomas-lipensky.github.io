---
title: PgSQL (PostgreSQL)
---

## Odkazy

[Článek na linuxsoft](http://www.linuxsoft.cz/article.php?id_article=1398)

## Příkazová řádka

### Záloha / obnovení zálohy databáze

`pg_dump dbname > outfile`  
`pg_dump -h db_server -U db_user -W db_name > db.20070725.dump`

`psql dbname < infile`  
`pg_dumpall > všechny.sql` ... zazálohuje vše do txt souboru všechny.sql  
`psql -f všechny.sql postgres` ... obnoví vše z txt souboru všechny.sql

### Klient

`psql -h HOSTNAME -p 5432 -U UŽIVATEL DATABÁZE` ... připojení klientem do databáze

## PostgreSQL příkazy a SQL jazyk

### Uživatelé/skupiny

`CREATE GROUP skupina WITH USER uživatel1, uživatel2` ... vytvoří skupinu skupina s uživateli uživatel1, uživatel2  
`ALTER GROUP skupina ADD USER uživatel3, uživatel4` ... přidá uživatele uživatel3, uživatel4  
`ALTER GROUP skupina DROP USER uživatel3, uživatel4` ... odebere uživatele uživatel3, uživatel4  
`ALTER GROUP skupina RENAME TO skupinaa` ... přejmenuje skupinu skupina na skupinaa  
`createuser --help` ... konzolový příkaz  
`CREATE USER uživatel1 CREATEUSER` ... vytvoří uživatele uživatel1 pomocí SQL příkazu

### Práva

`\z mytable` ... vylistuje práva mytable  
`GRANT INSERT ON uživatelé TO PUBLIC;` ... přidá právo INSERT na tabulku uživatelé všem uživatelům  
`GRANT ALL PRIVILEGES ON uživatelé TO tomas;` ... přidá všechna práva na tabulku uživatelé uživateli tomas  
`GRANT SELECT, UPDATE, INSERT ON uživatelé TO GROUP admins;` ... přidá práva SELECT, UPDATE, INSERT na tabulku uživatelé skupině admins  
`CREATE ROLE role1 NOLOGIN ENCRYPTED PASSWORD '123mzdy';`  
`ALTER ROLE role1 WITH LOGIN;` ... povolí roli role1 se přihlašovat  
`GRANT SELECT, INSERT, UPDATE, DELETE ON uživatelé TO role1;`  
`GRANT role1 TO petr;` ... přidá uživatele petr ke členům role role1

### Tabulky

`\d` ... seznam všech tabulek  
`\d uživatelé` ... popis tabulky uživatelé  
`CREATE TABLE uživatelé (id bigserial NOT NULL, name char(50), pwd char(32));` ... vytvoří tabulku uživatelé se sloupci id, name, pwd  
`CREATE TABLE tabulka1 OWNER vlastník1;` ... vytvoří tabulku tabulka1, kterou vlastní vlastník1  
`ALTER TABLE uživatelé ADD COLUMN přezdívka character varying(50) DEFAULT 'bez přezdívky';` ... přidá sloupec do tabulky  
`ALTER TABLE uživatelé ALTER COLUMN přezdívka SET NOT NULL;` ... zmodifikuje sloupec  
`ALTER TABLE uživatelé ALTER COLUMN přezdívka DROP DEFAULT;` ... odebere výchozí hodnotu sloupce  
`alter table changes ALTER COLUMN owner set data type varchar(40);` ... změní datový typ sloupce

### Data v tabulkách

`INSERT INTO uživatelé VALUES(0,'marek', '')` ... vloží řádek 0,marek,'' do tabulky uživatelé  
`UPDATE uživatelé SET id=1, pwd='123' WHERE login='marek';` ... změní řádek 0,marek,'' na 1,marek,123  
`UPDATE table SET email = title;` ... zkopíruje hodnoty sloupce title do sloupce email  
`DELETE FROM uživatelé WHERE id=1` ... smaže řádek v tabulce, u kterého je id=1  
`SELECT * FROM uživatelé;` ... vylistuje řádky z tabulky uživatelé  
`SELECT DISTINCT name FROM uživatelé;` ... vylistuje jen sloupec name ze všech řádků v tabulce uživatelé, ukáže jen unikátní hodnoty (pokud 2 hodnoty jsou stejné, ukáže jen jednu)  
`SELECT id, name FROM uživatelé where id>3;` ... vylistuje jen hodnoty id a name ze všech řádků v tabulce uživatelé, u kterých je id>3  
`SELECT id, name FROM uživatelé where id>3 ORDER BY id DESC;` ... jako v předchozím, seřadí hodnoty sestupně (ASC - vzestupně)  
`UPDATE tickets set owner=sub.email from ( select email, user_id from users ) as sub where tickets.admin_id=sub.user_id;` ... složitý update ze selectu

### Vnitřní funkce psql

`timeofday();` ... aktuální datum a čas

## SQL

select t1.a, t2.b FROM t1 inner join t2 ON t1.c=t2.c WHERE t2.c=0;
