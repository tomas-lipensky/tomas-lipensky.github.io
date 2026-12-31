---
title: Infosphere Guardium Data Encryption - GDE
---

## Externí odkazy

[System Requirements](http://www-01.ibm.com/support/docview.wss?uid=swg27027174)  
[Firewall pravidla pro GDE](http://www-01.ibm.com/support/docview.wss?uid=swg21569674)  
[Must gather skript který posbírá důležité informace o službě](http://www-01.ibm.com/support/docview.wss?uid=swg21579891)  

## DSE

DSM - Data Security Manager - server, kde se spravují (nastavují) klíče, agenti, politiky

Web management jede na portu 8445.

## Instalace DSE

[Popis instalace a registrace GDE](http://www-01.ibm.com/support/docview.wss?uid=swg21694412)  
[Problémy s instalací](http://www-01.ibm.com/support/docview.wss?uid=swg21960032)  

### Start/stop/info

`service cgss restart`  
`/opt/vormetric/DataSecurityExpert/agent/vmd/bin/check_host`  
ssh HOST -l cliadmin;  system; restart  
`vmsec status | grep -i vmd_URL`

## konfigurace

`/opt/vormetric/DataSecurityExpert/agent/vmd/bin/register_host`

## logy

/var/log/vormetric/vorvmd_root.log  
C:\ProgramData\Vormetric\DataSecurityExpert\agent\log\vorvmd.log  

## Ovládání příkazovou řádkou

[`vmssc`](http://www.ibm.com/developerworks/cloud/library/cl-installguardium/) `-s $DSM_HOST_IP -u $DSM_LOGIN_NAME -p $DSM_LOGIN_PASSWD -d $DSM_DOMAIN server` ... připojení na server  
./vmssc server show -h vormetric.dsm  
`./vmssc host add -G $AGENT_HOST` ... přidání hosta  
./vmssc key add -a -h 239-key  
`./vmssc key show AgentKey-256` ... seznam klíčů  
`./vmssc policy add` ... přidání politiky  
`./vmssc policy show -f policy.xml default_wide_open_policy`  
`./vmssc host addgp -p default_wide_open_policy -d /tmp/VMSSC/encrypt $AGENT_HOST`  

## FS Agent

Jiný název pro agenty je VTE - Vormetric Transparent Encryption, starší název VEE - Vormetric Encryption Expert

### start/stop/info

`service secfs start`  
`systemctl stop secfs-init`  
`systemctl stop secfs-fs`  

`vmd -v` ... verze agenta  
`/var/log/vormetric/vordb2_usr.log`  
`vmd/bin/agentinfo` ... vytvoří souhrn informací o Agentovi například pro IBM support  
`vmd/bin/check_host -a -d` ... hostname a IP adresa agenta  
`vmd/bin/agent_cert_mgr vmd view certificate agentsrvr` ... seznam certifikátů  
`vmd/bin/agent_cert_mgr vmd view certificate agent` ... seznam certifikátů  
`vmd/bin/vmsec status` ... status agenta  
`vmd/bin/vmsec checkinstall` ... otestuje, zda jsou moduly jádra funkční  
`vmd/bin/dataxform --version`  
`secfsd -status guard` ... seznam aktivních zabezpečených Filesystémů  
`secfsd -status auth`  
`secfsd -status lockstat`  
`secfsd -status policy` ... seznam aktivních politik  

### install

`./vee-fs-xxxxxx.bin` ... interaktivní mód  
`sh vee-fs-xxxxxx.bin -e` ... rozbalí jen balíček  

## Registrace agenta

vmd/bin/register_host
[Problémy s registrací agenta](http://www-01.ibm.com/support/docview.wss?uid=swg21694500)  
[Problémy se zastavením agenta](http://www-01.ibm.com/support/docview.wss?uid=swg21689892)

```bash
cat 'SERVER_HOSTNAME=server
AGENT_HOST_NAME=agent
#AGENT_HOST_PORT=1212
#STRONG_ENTROPY=1 # pro použití /dev/random
#PKCS11_PASSWKORD=heslo - když už je agent registrován
#ONEWAY_COMMS=0' > vee-fs.txt
```

`./vee-fs-xxxxxx.bin -s vee-fs.txt` ... automatický mód  
`./vee-fs-xxxxxx.bin -e` ... rozbalí pouze pkg/bff/rpm balíček  
`pkgadd -d ./vee-fs/*.pkg` ... instalace na solarisu, pro bff, rpm se použije nativní příkaz pro instalaci balíčku  
`installp -aX -d ./vee-fs-*.bff vee.fs`  
`/opt/vormetric/DataSecurityExpert/agent/vmd/bin/uninstall`

## logy

`/var/log/vormetric/secfsd.log`  

## DB2 agent

db2 backup database testdb compress comprlib /opt/IBM/DB2TOOLS/LUWEncryptionExpert/agent/db2/lib/libeetdb2.so
