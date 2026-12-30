---
title: WebSphere MQ
---

## Externí odkazy

[Infocentral o MQ 6.0](http://publib.boulder.ibm.com/infocenter/wmqv6/v6r0/index.jsp?topic=/com.ibm.mq.branding.doc/help_home_wmq.htm)  
[WebSphere MQ v6 na Linuxu](http://publib.boulder.ibm.com/infocenter/wmqv6/v6r0/index.jsp?topic=/com.ibm.mq.amq1ac.doc/lq10120_.htm)  
[Infocentral o MQ 7.0](http://publib.boulder.ibm.com/infocenter/wmqv7/v7r0/index.jsp?)  
[WebSphere MQ Support](http://www-947.ibm.com/support/entry/portal/Overview/Software/WebSphere/WebSphere_MQ)  
[Doporučené FIXy pro MQ](http://www-01.ibm.com/support/docview.wss?uid=swg27006037)  
[MQ SupportPacs](http://www-01.ibm.com/support/docview.wss?uid=swg27007205)  
[Product overview](http://www-01.ibm.com/software/integration/wmq/)  
[WebSphere MQ Explorer](http://www-01.ibm.com/software/integration/wmq/explorer/downloads/) ... GUI na nastavování a ovládání MQ  
[Top 15 best practice for MQ](http://www.ibm.com/developerworks/websphere/library/techarticles/0807_hsieh/0807_hsieh.html)  
[MQ cheat sheet](http://bencane.com/2013/04/22/websphere-mq-cheat-sheet-for-system-administrators/)  
[MQ read only nastavení pro uživatele](https://www.ibm.com/support/knowledgecenter/SSFKSJ_8.0.0/com.ibm.mq.sec.doc/q013740_.htm)  

## Soubory, adresáře, konfigurace

`/opt/mqm` ... adresář s MQ  
`/var/mqm/qmgrs` ... fronty MQ Manageru  
`/var/mqm/mqs.ini` ... konfigurace MQ  
`/var/mqm/mqclient.ini`  
`/var/mqm/qmgrs/QM_ELIX_PRD1/qm.ini`  

## Stop/Start

`endmqlsr` ... stop MQ listeneru  
`endmqm QM_DEV` ... zastaví MQ managera  

## Informace

`dspmqver` ... napíše verzi MQ  
`mqrc 2009` ... informace o Reason Codu RC 2009  

## [Procesy](https://www.ibm.com/developerworks/community/blogs/messaging/entry/an_introduction_to_websphere_mq_queue_manager_processes30?lang=en)

`amqzxma0` ... Execution controller – rodičovský proces queue manageru  
`amqzlaa0` ... Agent – přijímá dotazy od aplikací, odpovídá na ně, součást queue manageru  
`amqzmur0` ... restartable (mur0) – logovací proces transačních informací do log souboru  
`amqzmuc0` ... critical (muc0) – logovací proces transačních informací do log souboru  
`amqzfuma` ... Object Authority Manager – autorizuje připojující aplikační procesy  
`amqrmppa` ... Channel pooler – přebírá dotazy od listeneru a předává je agentovi  
`amqrrmfa` ... repository process – proces starající se v clusteru o služby v rámci repository queue  
`runmqlsr` ... listener – naslouchá na TCP příchozí spojení do queue managera  

## Logy

Zapnutí rozšířeného logování: [http://www-01.ibm.com/support/docview.wss?uid=swg21660642](http://www-01.ibm.com/support/docview.wss?uid=swg21660642)  
`/var/mqm/qmgrs/*/errors/*.LOG`  
`/var/mqm/errors/*.LOG`  

## Práce se MQ Managerem

`crtmqm test` ... (Create MQ Manager) vytvoří lokální MQ manager "test" a nadefinuje příslušné objekty  
`crtmqm -sa -u DEVQMGR.DLQ DEVQMGR` ... vytvoří frontu DEVQMGR a Deadletter frontu DEVQMGR.DLQ  
`strmqm test` ... (Start MQ Manager) spustí MQ Manager  
`dspmq` ... ukáže běžící MQ managery  
`endmqm test` ... (End MQ Manager) ukončí běžícího MQ Managera  
`dltmqm test` ... (Delete MQ Manager) smaže MQ managera  

`dspmqcsv test` ... ukáže stav Command Serveru i MQM test  
`endmqcsv test` ... zastaví Command Server i MQM test  
`strmqcsv test` ... spustí Command Server i MQM test  

`setmqaut -m QM1 -n QM1.QUEUE -t queue -g users +put` ... nastaví MQ autoritu pro queue manager QM1, frontu QM1.QUEUE typu "queue" pro skupinu users tak, že přidá právo na "put"  
`setmqaut -m QM1 -n QM1.QUEUE -t queue -g users -all +put` ... nastaví MQ autoritu pro queue manager QM1, frontu QM1.QUEUE typu "queue" pro skupinu users tak, že přidá právo na "put" a vypne ostatní  

`jmsadmin` ... ovládání JMS  

### run MQ Script Commands - [runmqsc](mqsc.html)

[`runmqsc`](mqsc.html) `test` ... (Run MQ's commands) administrační konzola pro MQM test, něco jako wsadmin  
`echo "dis qmgr" |` [`runmqsc`](mqsc.html) ... zadání příkazu pro runmqsc  
`echo "dis q(*)" |` [`runmqsc`](mqsc.html) ... seznam front v MQM  
[`runmqsc`](mqsc.html) `QM1 < commands.mqrc` ... spuštění příkazu ze souboru  

## MQSeriesSamples – utility pro MQ v rámci balíčku samples

`/opt/mqm/samp/bin/amqsput test QM1 < messages.txt` ... vloží zprávu do fronty test v queue manageru QM1  
`/opt/mqm/samp/bin/amqsget test QM1` ... vezme zprávu z fronty test v queue manageru QM1  
`amqsspx -m QM2 -w unlimited -t /global/recipes` ... zapne odběr (subscribe) diskuze (topic) /global/recipes v QM2  
`amqsmon -m QM2 -t statistics > stat.txt` ... zapíše nasbírané statistiky do souboru  
`amqsmon -m QM2 -t accounting > acc.txt` ... zapíše nasbíraný accounting (operace) do souboru

## pojmy

MCA ... Message Channel Agent - posílá zprávy z front do jiných, například z remote front do local front na jiných QM  
TQ ... Transmission Queue  
MQMD ... MQ Message Detail - Hlavička zprávy  
XMQH ... Transmission queue header - rozšíření MQMD hlavičky o zprávy během přenosu  
CCSID ... Coded Character Set ID - informace o kódování, spolu s "Encoding" a "Format" jsou informace o formátu zprávy v MQMD - používá se pro konverze na začátku nebo na konci řetězce  

## MQ klient

`SET MQSERVER=CHANNEL1/TCM/localhost(9002)`  
`SET MQCHLLIB=C:\m1m` ... nastavení proměnné MQCHLLIB pro MQ klienta  
`SET MQSSLKEYR=C:\KEYS\key` ... nastavení lokace KDB klíčenky (`C:\KEYS\key.kdb`)  
`amqsgbrc QUEUE` ... otestuje klienta – vylistuje obsah fronty QUEUE  

## Ostatní

`amqiclen` ... clear mqm owned IPC resource  
`ipcrm` ... clear any resources not cleared by amqiclen  
`crtmqcvx` ... provádí konverze na převod kódování, formátu atd.
