---
title: Couch DB
---

Couch DB patří mezi nerelační (NoSQL) databáze, tedy databáze dvojic (klíč, hodnota). Couch DB je databáze, která běží jako služba, tedy typu server–klient.
Výchozí port pro Couch DB je 5984. CouchDB komunikuje přes HTTP/JSON, tedy HTTP je rámec, ve kterém je uzavřena zpráva ve specifikaci [JSON](http://json.org).

## Externí odkazy

[couchdb.apache.org](http://couchdb.apache.org/) - domovské stránky

## Start/stop/status

`/etc/init.d/couchdb start/stop` ... start/stop databáze

## Konfigurace

`/etc/couchdb/default.ini`

## JSON, Ovládání, atd

`http://localhost:5984/` - `{"couchdb":"Welcome","version":"0.10.0"}` ... úvodní JSON zpráva  
`http://localhost:5984/_utils` ... administrační rozhraní  
`http://localhost:5984/atf` ... informace o databázi atf  
`http://localhost:5984/atf/05123432fd1234123a41234123d` - `{"_id":"05123432fd1234123a41234123d","_rev":"4-bea1234123412","first_name":"Tomas","last_name":"Lipensky","preferred_dbs":["couchdb","berkeleydb"]}` ... vypíše prvek o zadaném klíči  
`curl -X PUT http://localhost:5984/atf/05123432fd1234123a41234123d -d '{"_rev":"4-bea1234123412","first_name":"Tom","last_name":"Mot"}'` ... změna položky, revize je povinná položka, po updatu se změní číslo revize  
`curl -X POST http://localhost:5984/atf -d '{"first_name":"Petr","last_name":"Pan"}'` ... vytvoří nový záznam  
`curl -X GET http://localhost:5984/atf` ... ukáže opět informace o databázi atf
