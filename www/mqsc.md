---
title: WebSphere MQ
---

## Externí odkazy

[Infocentral MQ 7.0 - Script (MQSC) Command Reference](http://publib.boulder.ibm.com/infocenter/wmqv7/v7r0/index.jsp?topic=%2Fcom.ibm.mq.csqzaj.doc%2Fsc10120_.htm)  

## MQ Script Command - spuštění

`runmqsc test` ... (Run MQ's commands) administrační konzola pro MQM test, něco jako wsadmin  
`echo "dis qmgr" | runmqsc` ... zadání příkazu pro runmqsc  
`runmqsc QM1 < commands.mqrc` ... spuštění příkazu ze souboru  

## Příkazy MQ pro runmqsc

`alter qmgr SCMDSERV(MANUAL)` ... změní hodnotu SCMDSERV na MANUAL  
`alter channel('QM1.Client') chltype(svrconn) scyexit('svsex.dll(sventry)') scydata('bonza')` ... změní security exit pro kanál a user data pro security exit  
`ALTER QMGR SSLKEYR('/var/key')` ... nastavení SSL klíčenky  
`DEFINE AUTHINFO(LDAP1) AUTHTYPE(CRLLDAP) CONNAME('ldap(389)') LDAPUSER('cn=user') LDAPPWD('heslo')` ... definice LDAP serveru 1  
`DEFINE NL(LDAPNL) NAMES(LDAP1, LDAP2)` ... nastavení autentifikačních zdrojů  
`ALTER QMGR SSLCRLNL(LDAPNL)`  
`end` ... konec runmqsc  
`def ql('FRONTA')` ... vytvoří frontu o názvu FRONTA  
`dis ql(*)` ... seznam všech front  
`dis ql(*) CURDEPTH` ... ukáže jen parametr CURDEPTH u všech front (počet zpráv ve frontě)  
`dis ql('q1')` ... ukáže parametry fronty q1  
`dis ql('q1') CURDEPTH` ... ukáže jen parametr CURDEPTH u fronty q1  
`dis qmgr` ... ukáže detaily MQM  
`dis qmgr SCMDSERV` ... ukáže jen parametr SCMDSERV v MQM  
`dis chs(*)` ... ukáže channel status  
`dis chl(*)` ... ukáže seznam všech kanálů  
`dis chl(SYSTEM.AUTO.RECEIVER)` ... ukáže parametry kanálu SYSTEM.AUTO.RECEIVER  
`display channel('QM1.Client') chltype(svrconn) scyexit scydata` ... ukáže security exit pro kanál QM1.Client, typ kanálu server connection  
`display channel('QM1.Client') chltype(clntconn) scyexit scydata` ... ukáže security exit pro kanál QM1.Client, typ kanálu client connection  
`DISPLAY CHANNEL(SYSTEM.DEF.SERVER) CHLTYPE` ... ukáže parametr CHLTYPE u kanálu SYSTEM.DEF.SERVER  
`start chl(SYSTEM.DEF.SERVER)` ... spustí kanál SYSTEM.DEF.SERVER  
`stop chl(SYSTEM.DEF.SERVER)` ... zastaví kanál SYSTEM.DEF.SERVER  
`startlistener('LISTENER.TCP')` ... spustí listener  
`define qlocal('LAB01.Test.Queue') replace` ... vytvoří novou lokální frontu  
`define channel('QM1.Client') chltype(svrconn) replace` ... vytvoří nový kanál  
`define channel('QM1.Client') chltype(clntconn) conname('localhost(9001)') qmname(QM1) replace` ... změní kanál  
`refresh security type(SSL)` ... restartuje SSL spojení  

`DISPLAY CLUSQMGR` ... ukáže info o clusteru  
`SUSPEND QMGR` ... ubere queue manager z clusteru  
`RESUME QMGR` ... vrátí queue manager do clusteru  
`REFRESH CLUSTER` ...  
`RESET CLUSTER` ...  

### Statistiky, monitoring, accounting

`DISPLAY QSTATUS(QUEUE)` ... monitoring – ukáže stav fronty – všechny parametry  
`DIS QSTATUS(QUEUE) MONITOR` ... monitoring – ukáže parametr MONITOR u fronty QUEUE  

## Příklady

### Přeposlání zpráv na vzdálenou frontu

`runmqsc QM2`  
`DEF QL(SECRETS)`  
`DEF CHANNEL(QM1.QM2) CHLTYPE(RCVR)` ... vytvoří kanál

`runmqsc QM1`  
`DEF QR(SECRETS) RNAME(SECRETS) RQMNAME(QM2) XMITQ(QM2)` ... vytvoří vzdálenou frontu SECRETS na vzdáleného managera QM2, vzdálenou frontu SECRETS a skrze transmission queue QM2  
`DEF QL(QM2) USAGE(XMITQ)` ... vytvoří lokální frontu QM2 typu transmission  
`DEF CHANNEL(QM1.QM2) CHLTYPE(SDR) CONNAME(localhost(9002)) XMITQ(QM2)` ... vytvoří kanál typu Sender na port localhost:9002 a na transmission queue QM2

### Příklady: Nastavení SSL klíče

`dis qmgr SSLKEYR` ... ukáže adresář s SSL klíči  
`alter qmgr SSLKEYR(/var/mqm/qmgr/test/ssl/keys)` ... změní parametr  
`dis chl(SYSTEM.DEF.SERVER) SSLCIPH SSLPEER` ... ukáže parametry kanálu  
`alter chl('CH_SEND') CHLTYPE(RCVR) SSLCIPH('CIPHER_OF_KEY') SSLPEER('CN=*:OTHER_QMGR,O=COMPANY')` ... nastavení parametrů
