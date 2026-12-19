---
title: Oracle Warehouse Builder
---

## Externí odkazy

[OWB na wiki](http://en.wikipedia.org/wiki/Oracle_Warehouse_Builder)  
[Seznam tabulek repozitáře k auditování a monitorování OWB](https://www.db.bme.hu/files/Manuals/Oracle/Oracle11gR2/owb.112/e10584/api_2runviews.htm#CHDHJGBE)

## Popis

OWB je klientský nástroj (klient - GUI program, který se připojí k nějaké Oracle Repository) na navrhování datových skladů.
OWB definuje zdroje dat (databáze, soubory, aplikace atd) a cíle - warehouse (DB2, Oracle atd), transformace, dimenze (hierarchie), atd.  
Jako repozitář potřebuje vždy Oracle DB, kde si ukládá metadata a používá nástrojů Oracle DB na řízení skladu (scheduler, PLSQL pro transformace atd).

## Soubory/cesty

$ORACLE_HOME/owb

## Příkazy

reposinst.sh ... příkaz na vytvoření repozitáře OWB na OracleDB.
