---
title: Mongo DB
---

Mongo DB patří mezi nerelační (NoSQL) databáze, tedy databáze dvojic - (klíč, hodnota). Mongo DB je databáze, která běží jako služba, tedy typu Server - Klient.
Výchozí port pro Mongo DB je 27017.

## Externí odkazy

[Inside MongoDB: the Internals of an Open-Source Database](https://www.slideshare.net/mdirolf/inside-mongodb-the-internals-of-an-opensource-database) - prezentace o vnitřní architektuře MongoDB

## Start/stop/status

`service mongod start/stop` ... start/stop databáze

## Konfigurace

`dig SRV _mongodb._tcp.hk-prod.h8dkbpg.mongodb.net` ... informace o serverech, které obsluhují MongoDB cluster na mongodb.com  
`dig TXT  dxl-cz-pre.hr9bm.mongodb.net` ... informace o replice na mongodb.com  
`nslookup -type=srv dxl-cz-pre.hr9bm.mongodb.net`  
`nslookup -type=txt dxl-cz-pre.hr9bm.mongodb.net`  
`nslookup -type=srv _mongodb._tcp.dxl-cz-pre.hr9bm.mongodb.net`

## JSON, ovládání atd

`mongo --quiet dhsreport --eval "db.getCollectionNames().join('\n')"` ... spustí mongo příkaz z příkazové řádky  
`mongo "mongodb+srv://SERVER" --username USER -p HESLO` ... připojení do interaktivního módu

## Příkazy v mongo klientovi

`show dbs` ... seznam databází  
`use testdb` ... přepne se do databáze testdb, i když neexistuje (vytvoří se prvním záznamem)  
`db.dropDatabase()` ... smaže databázi  
`show collections` ... seznam collection - tabulek  
`db.system.namespaces.find()` ... jiný způsob listování collections  
`db.createCollection("COLLECTION")`  
`db.COLLECTION.count()` ... počet řádků v tabulce COLLECTION  
`db.COLLECTION.deleteMany({})` ... smaže všechny řádky  
`db.COLLECTION.deleteOne( { _id: "563237a41a4d68582c2509da" } )` ... smazání řádku  
`db.COLLECTION.insert({"name":"tutorials point"})` ... vloží záznam do collection COLLECTION  
`db.COLLECTION.explain("executionStats").find(  { $and: [ { "userRole":"owner", "userId":"10022"} ] } )` ... ukáže, jak se zpracoval dotaz, kolik času zabral atd.  
`db.COLLECTION.find().pretty()` ... vylistuje všechny dokumenty (záznamy) v kolekci COLLECTION v pěkném JSON zápisu  
`db.COLLECTION.find({"item.updated_iso": "2018-03-13T15:54:44+0100"}, {href: 1, "item.updated_iso": 1})` ... filtr: jen záznamy, kde je item.updated_iso rovno danému řetězci, ukazuje jen "href" záznam a `_id`  
`db.COLLECTION.find({"item.created": { $gt: 1512054095781 }}).hint( "INDEX1" )` ... filtr za použití "větší než", vynucuje hledání pomocí indexu INDEX1  
`db.COLLECTION.updateMany({}, {$set: {pozdrav: "Ahoj"}})` ... nastaví na všech záznamech vlastnost pozdrav na Ahoj  
`db.COLLECTION.update({}, {$set: {pozdrav: "Ahoj"}})` ... nastaví na prvním záznamu vlastnost pozdrav na Ahoj  
`db.COLLECTION.update({_id: "127893142751892"},{$set: {pozdrav: "Ahoj"}})` ... úprava záznamu s `_id=127893142751892`  
`db.COLLECTION.drop()` ... smaže collection  
`db.COLLECTION.createIndex({ "userId": 1 }, { unique: true, name: "mujIndex"})` ... vytvoří index setříděný podle userId, unikátní záznamy, index se bude jmenovat mujIndex  
`db.COLLECTION.getIndexes()` ... seznam indexů pro tabulku COLLECTION  
`db.COLLECTION.hideIndex("INDEX")` ... skryje index - nebude se používat  
`db.COLLECTION.unhideIndex("INDEX")` ... znovu aktivuje index  
`db.COLLECTION.dropIndex("INDEX")` ... smaže index INDEX v tabulce COLLECTION  

```sql
db.post.insert([
   {
      title: 'MongoDB Overview',
      description: 'MongoDB is no sql database',
      by: 'tutorials point',
      url: 'http://www.tutorialspoint.com',
      tags: ['mongodb', 'database', 'NoSQL'],
      likes: 100
   },

{
      title: 'NoSQL Database',
      description: "NoSQL database doesn't have tables",
      by: 'tutorials point',
      url: 'http://www.tutorialspoint.com',
      tags: ['mongodb', 'database', 'NoSQL'],
      likes: 20,
      comments: [
         {
            user:'user1',
            message: 'My first comment',
            dateCreated: new Date(2013,11,10,2,35),
            like: 0
         }
      ]
   }
])
```

## Bezpečnost

`db.getUsers()` ... seznam uživatelů  
`db.createUser({user: "reportsUser", pwd: "abcdefgh", roles: [{ role: "read", db: "reporting" },{ role: "readWrite", db: "accounts" }]})` ... vytvoří uživatele  
`db.dropUser("reportsUser")` ... smaže uživatele  

## Backup

`db.ZDROJ.find().forEach((doc) => {db.CIL.insert(doc);}) && print("HOTOVO!");` ... záloha kolekce, kopírování kolekce  

## Import/Export

`mongoexport -d dbname -c colname | gzip > dump.txt.gz`  
`zcat dump.txt.gz | mongoimport -d dbname -c colname`  
`mongoimport -d db -c collection --jsonArray --file soubor.json`  
`mongodump` ... export všech databází a tabulek  
`mongodump --archive=databaze.gz --gzip --db databaze` ... export jedné databáze  
`mongorestore` ... restore databáze z dumpu  
`mongorestore -d 0 ./0 --drop`
