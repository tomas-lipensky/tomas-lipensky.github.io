---
title: Oracle SQL
---

Administrace Oracle se nachází na stránkách [Oracle](oracle.html).

## Externí odkazy

[Úvod](http://www.abclinuxu.cz/clanky/navody/oracle-1-uvod-distribuce-oraclexe) na abc linuxu  
[Rychlejší aplikace](http://www.dbsvet.cz/view.php?cisloclanku=2008112101) na db světě  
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
[Obrázek](http://a5.sphotos.ak.fbcdn.net/hphotos-ak-snc3/11039_104638359549190_100000090807855_123129_1238581_n.jpg) - jak hezké mohou být SQL dotazy

### Spuštění SQL skriptu v sqlplus

@/tmp/createtable.sql

## Tabulky

### Datové typy pro tabulky

<dl>
	CHAR(20) ... pole pro řetězec dlouhý 20 znaků
	VARCHAR(20) ... pole pro řetězec dlouhý až 20 znaků
	DATE ... datum a čas
	INTEGER ... celé číslo
	NUMBER ... Reálné číslo, až 38 znaků dlouhé. NUMBER(6,2) je omezení čísla na max délku xxxx.xx
	BINARY_FLOAT ... (Oracle >= 10) binární reprezentace reálného čísla - 32-bitu - úspornější a rychlejší než NUMBER. Hodnoty např. 96.56f, BINARY_FLOAT_NAN, BINARY_FLOAT_INFINITY
	BINARY_DOUBLE ... (Oracle >= 10) binární reprezentace reálného čísla - 64-bitu - úspornější a rychlejší než NUMBER. Hodnoty např. 96.56D, BINARY_DOUBLE_NAN, BINARY_DOUBLE_INFINITY
</dl>

### Vytváření tabulek

CREATE TABLE zákazníci (  
  id_zákazníka INTEGER CONSTRAINT zákaznický_pk PRIMARY KEY ... číslo pro id zákazníka - primární klíč (PRIMARY KEY - musí být unikátní číslo, nesmí existovat stejné)  
  jméno VARCHAR(10) NOT NULL ... neprázdný údaj pro jméno - až 10 znaků  
  příjmení VARCHAR(10) NOT NULL  
  narození DATE  
  telefon VARCHAR(20)  
); ... vytvoření tabulky  
id_zákazníka INTEGER CONSTRAINT zákaznický_pk PRIMARY KEY ... číslo pro id zákazníka - primární klíč (PRIMARY KEY - musí být unikátní číslo, nesmí existovat stejné)

CREATE TABLE nákupy (  
  id_zákazníka INTEGER CONSTRAINT zákaznický_pk PRIMARY KEY  
  datum DATE
  zákazník INTEGER CONSTRAINT zákazník_fk REFERENCES ZÁKAZNÍCI(id_zákazníka) ... vzdálený klíč (foreign key) - odkaz na záznam jiné tabulky (na primární klíč id_zákazníka)  
  zaplaceno NUMBER(8,2)
);

### Popis tabulky

DESCRIBE zákazníci; popíše sloupce, proměnné a podmínky nenulovosti tabulky zákazníci

## Záznamy v tabulce

### Vkládání

INSERT INTO zákazníci (id_zákazníka, jméno, příjmení) VALUES (1, 'Alois', 'Skřivánek');

### Mazání

DELETE FROM zákazníci WHERE id_zákazníka = 1; ... smaže celý řádek s položkou id_zákazníka 1

### Modifikace

UPDATE zákazníci SET jméno = 'Albert' WHERE id_zákazníka = 1; ... modifikuje záznam jméno u řádku s id_zákazníka 1

### Výpis

SELECT * FROM zákazníci;

## PL/SQL

PL/SQL (Procedural Language) rozšiřuje možnosti SQL o bloky, deklarace proměnných, podmínky, smyčky, kurzory a definice procedur a funkcí

```
CREATE OR REPLACE PROCEDURE update_zákazníka (
 p_id_zákazníka IN zákazníci.id_zákazníka%TYPE
 p_faktor IN NUMBER
) AS počet_nákupů INTEGER;
BEGIN
 -- popis
 SELECT COUNT(*) INTO počet_nákupů FROM nákupy WHERE zákazník=p_id_zákazníka;
 IF počet_nákupů < p_faktor THEN
  UPDATE zákazníci SET popis = "málo nakupuje" WHERE id_zákazníka = p_id_zákazníka;
  COMMIT;
 END IF;
EXCEPTION
 WHEN OTHERS THEN
  ROLLBACK;
END update_zákazníka;
```
