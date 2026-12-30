---
title: Databáze
---

## Druhy databází

SQL databáze splňují tzv. ACID:  
ACID - Atomicity - transakce buď proběhne v pořádku, nebo se neprovede vůbec, Consistency - Dobrý stav před transakcí => dobrý stav po transakci, Isolation - transakce jsou nezávislé, operace čekají, až jiné operace jsou zcela aplikovány na stejných datech, Durability - provedené změny v DB překvapí pád systému (log).

Nerelační databáze splňují tzv. BASE:  
Basically Available, Soft-state, Eventual consistency)

## Relační (SQL) databáze

[MariaDB/MySQL](mysql.html)
[PostgreSQL](postgresql.html)
[IBM DB2](db2.html)
[Oracle](oracledb.html), [Oracle SQL](oraclesql.html)
[MSSQL](mssql.html)
[SQLite](sqlite.html)
[Teradata](terradata.html)
[Derby](derby.html)
Informix
Sybase IQ
Sybase

## Nerelační (NoSQL) databáze

[Berkeley DB](bdb.html)
[CouchDB](couchdb.html)
Cassandra
HBase
[Redis](redis.html)
Voldemort
MongoDB
Hypertable
Dynomite
BigTable

## Data explorem

[SQuirrel SQL](http://squirrel-sql.sourceforge.net/) - Java datový explorer

## Ovládáče

Aplikace využívající data z databáze potřebují pro komunikaci s databází ovladače, které jí umožňují komunikovat s daným typem databáze. Seznam základních typů ovladačů:

ODBC ... Open DataBase Connectivity - MS vytvořené standardizované API pro široké spektrum OS  
JDBC typ 1 ... Java Database Connectivity - známý také jako JDBC-ODBC most - využívá pro komunikaci existující ODBC ovladač. Potřebuje také nativní ovladače pro daný OS aby mohl komunikovat s ODBC.  
JDBC typ 2 ... Javový ovladač využívající nativní API ovladač - Plně javovský ovladač, který využívá knihovny lokálně nainstalovaného DB klienta. Ovladač konvertuje JDBC metody na nativní volání DB API. Nevhodné pro applety.  
JDBC typ 3 ... Plně javovský síťový protokol pro Middleware mezivrstvu - Plně javovský ovladač komunikuje s middlewarem, posílá JDBC API volání, Middleware je převádí na DB specifické volání a prepošílá do DB.  
JDBC typ 4 ... Plně javovský ovladač implementující Databázový protokol - Ovladač převádějící JDBC volání přímo na DB specifický protokol.  
JDBC typ 5 ... Speciální vysoko-funkční ovladače pro extra výkon (např. DataDirect Connect pro JDBC ovladače)
