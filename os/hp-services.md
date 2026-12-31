---
title: hp-services
---

## Procesy

`krm` ... démon na monitorování parametrů jádra, který využívá `kcusage`  
`vhand` ... vybírá procesy, které bude swapovat (page-in, page-out)  
`swagentd` ... démon, který se stará o balíčky. Čeká na `swagent`, nebo spouští `swagent`, který spouští dotazy a akce  
`swapper` ... deaktivuje procesy a tím jim zabraňuje swapovat (page-in, page-out)  

## Služby obecně

`who -r` ... ukáže aktuální runlevel  
`init 0[s,S,1,2,3,4]` ... zastavení, single, single s konzolí, single + FS mounted, multiuser, network multiuser + grafický, HP VUE. Spustí se, či zastaví služby, které jsou v `/etc/rcX.d`  

Služby:

- `/etc/rcX.d` ... linky do `/sbin/init.d`
- `/sbin/init.d` ... jednotlivé skripty ke službám
- `/etc/rc.config.d` ... nastavení ke službám. Nastavení přežije restart

`ch_rc -l -p CRON` ... výpis konfigurovatelných parametrů služby cron  
`ch_rc -a -p CRON=0` ... změna parametrů služeb – zakáže spouštění služby cron  
`grep -il cron /etc/rc.config.d/*` ... hledání konfiguračního souboru pro cron  
`/sbin/init.d/cron start[stop,start_msg,stop_msg]` ... start, stop, výpis závislostí služby cron  
`/sbin/init.d/template` ... předdefinovaný vzor pro službu  
`/etc/rc.log` ... log soubor spouštění/zastavování služeb  
`ctrl+\` ... přerušení skriptu startování/stopování služeb  

## Jednotlivé služby

`/sbin/init.d/cron` – `/etc/rc.config.d/cron` – `CRON`  
`/sbin/init.d/nfs.client` – `/etc/rc.config.d/nfsconf` – `NFS_CLIENT`  
`/sbin/init.d/nfs.server` – `/etc/rc.config.d/nfsconf` – `NFS_SERVER`  
`/sbin/init.d/nis.client` – `/etc/rc.config.d/namesvrs`  
`/sbin/init.d/nis.server` – `/etc/rc.config.d/namesvrs`  
`/sbin/init.d/sendmail` – `/etc/rc.config.d/mailsvrs`  
`/sbin/init.d/sshd` – `/etc/rc.config.d/sshd`  
`/sbin/init.d/xntpd` – `/etc/rc.config.d/netdaemons`  
`/sbin/init.d/dt.login` ... CDE grafické rozhraní  

### lpd

Zkontrolovat, zda tiskárna existuje:  
`ls -l /etc/lp/interface/name`  
`grep IP /etc/lp/interface/*`  
`ls -l /etc/lp/interface/model.orig/*` ... (velikost 1561 pro `dumb.mag` (wincor nebo ier), 18413 pro `laser.mag` (laser))  

Vytvoření tiskárny:  
`hppi -aq` ... zadat název síťové tiskárny nebo IP adresu (q – konec): IP  
`lpadmin` ... konfigurace tiskáren  
`lpadmin -xHP` ... odstraní tiskovou frontu `HP`  
`lsched` ... spouštění scheduleru  
`lpshut` ... zastaví scheduler  
`disable/enable HP` ... deaktivuje/aktivuje tiskovou frontu `HP`  
`accept/reject HP` ... spustí/zastaví tisk na tiskové frontě `HP`  

### Cluster

**info:**  
`cmviewcl`  

### swagent

`/sbin/init.d/swagentd stop`  
`/sbin/init.d/swagentd start`  
