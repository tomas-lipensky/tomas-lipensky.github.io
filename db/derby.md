---
title: Apache Derby
---

## Odkazy

[Starting ij](https://db.apache.org/derby/docs/10.7/tools/ttoolsij11815.html)  
[Download derby](http://db.apache.org/derby/derby_downloads.html)

## Derby Network Server

`$DERBY_HOME/setNetworkServerCP` ... nastaví CLASSPATH  
`$DERBY_HOME/startNetworkServer.bat` ... spustí network server  
`java -jar derbyrun.jar server start` ... alternativa k předchozím 2 příkazům  
`java -jar %DERBY_INSTALL%\lib\derbyrun.jar server shutdown` ... zastaví Derby Network Server

## Derby Client

`java -jar ~/derby/db-derby-10.12.1.1-bin/lib/derbyrun.jar org.apache.derby.tools.ij` ... spustí interaktivní mód Derby klienta  
`java -jar ~/derby/db-derby-10.12.1.1-bin/lib/derbyrun.jar org.apache.derby.tools.ij abc.sql` ... spustí SQL dávku v Derby klientovi  
`java org.apache.derby.tools.ij -Dderby.system.home=/home/bill/databases` ... spustí interaktivní mód, nastaví lokaci do adresáře s databázemi

#### IJ příkazy:

``connect 'jdbc:derby:/full/path/to/the/database/folder';`` ... připojení k souborovému kontejneru  
``connect 'jdbc:derby://localhost:1527/sample';`` ... připojení k listeneru  
`show connections;` ... ukáže připojení  
`show indexes;` ... ukáže indexy  
`show schemas;` ... ukáže schémata  
`show tables;` ... ukáže tabulky  
`describe TVC4.ACTIVITY;` ... popíše tabulku  
``run 'abc.sql';`` ... provede SQL z abc.sql souboru
