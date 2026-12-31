# Infosphere Guardium Data Encryption - GDE

## Externí odkazy

[Must gather skript, který posbírá důležité informace o službě](http://www-01.ibm.com/support/docview.wss?uid=swg21579891)  

## DSE

DSM - Data Security Manager - server, kde se spravují (nastavují) klíče, agenti, politiky

Web management jede na portu 8445.

### Start/stop/info

`service cgss restart`  

## FS Agent

Jiný název pro agenty je VTE - Vormetric Transparent Encryption, starší název VEE - Vormetric Encryption Expert

### start/stop/info

`vmd -v` ... verze agenta  
`/var/log/vormetrix/vordb2_usr.log`  
`service secfs start`  

#### install

`./vee-fs-xxxxxx.bin` ... interaktivní mód  

```bash
cat 'SERVER_HOSTNAME=server  
AGENT_HOST_NAME=agent  
#AGENT_HOST_PORT=1212  
#STRONG_ENTROPY=1 # pro použití /dev/random  
#PKCS11_PASSWORD=heslo - když už je agent registrovaný  
#ONEWAY_COMMS=0' > vee-fs.txt  
```

`./vee-fs-xxxxxx.bin -s vee-fs.txt` ... automatický mód  
`./vee-fs-xxxxxx.bin -e` ... rozbalí pouze pkg/bff/rpm balíček  
`pkgadd -d ./vee-fs/*.pkg` ... instalace na Solarisu, pro bff, rpm se použije nativní příkaz pro instalaci balíčků  
`installp -aX -d ./vee-fs-*.bff vee.fs`  
`/opt/vormetric/DataSecurityExpert/agent/vmd/bin/uninstall`

## DB2 agent

`db2 backup database testdb compress comprlib /opt/IBM/DB2TOOLS/LUWEncryptionExpert/agent/db2/lib/libeetdb2.so`
