---
title: HP-UX - cluster (Serviceguard)
---

## status

`cmviewcl` ... ukáže stav clusteru  
`cmviewcl -v` ... více ukecaný stav clusteru  
`cmviewcl -f line` ... řádkový výpis pro skripty  

## start/stop

`cmruncl -v` ... nastartuje cluster (`cmcld`)  
`cmrunnode -v node` ... přivede node znovu do clusteru  
`cmhaltnode` ... zastaví cluster  
`cmhaltcl -v` ... zastaví Cluster services  
`cmhaltpkg -v Package` ... zastaví balíček služeb a resourců  
`cmrunpkg -v -n SystemB Package` ... spustí balíček `Package` na node `SystemB`  
`cmmodpkg -e Package` ... zapne povolení přesouvání balíčku  
`cmmodpkg -e -n node Package` ... umožní nodu `node` přijímat balíček  

## Konfigurace

`/etc/cmcluster/cmclnodelist` ... seznam nodů  
`/etc/cmcluster/SD_CLUSTER.cfg` ... nastavení clusteru  
`cmquerycl -v [-q QS_HOST] -C cmclconfig.ascii -n node1 -n node2` ... vygeneruje prázdný konfigurační soubor s některými vyplněnými údaji  
`cmcheckconf -v -C /etc/cmcluster/cmclconf.ascii` ... otestuje syntaxi  
`cmapplyconf -v -C /etc/cmcluster/cmclconf.ascii` ... zkompiluje konfiguraci do binárního formátu  
`grep /usr/lbin/qs /etc/inittab` ... zjištění, zda je nakonfigurovaný Quorum Server  

## Logy

`/var/adm/syslog/syslog.log` ... informace o stavu a akcích  
`/var/adm/qs/qs.log` ... log Quorum Server démonu  
`/etc/cmcluster/<pkgname>/pkgname.cntl.log` ... logy o balíčcích v clusteru  
`/etc/cmcluster/package_name/control_script.log` ... logy kontrolních skriptů  

## Procesy

`/usr/lbin/cmclconfd` ... ServiceGuard Configuration Daemon – sbírá informace o clusteru (sítě, volume groupy). Spouští se v `/etc/inetd.conf`  
`/usr/lbin/cmcld` ... ServiceGuard Cluster Daemon – ovlivňuje členství v clusteru. Spouští se pod `cmcld`  
`/usr/lbin/cmlogd` ... ServiceGuard Syslog Log Daemon – používaný `cmcld` k zapisování syslog zpráv  
`/usr/lbin/cmlvmd` ... Cluster Logical Volume Manager Daemon – dohlíží na informace o volume groupě  
`/usr/lbin/cmomd` ... Cluster Object Manager Daemon – logy `/var/opt/cmom/cmomd.log` – poskytuje informace klientovi o clusteru. `/etc/inetd.conf`  
`/usr/lbin/cmsnmpd` ... Cluster SNMP subagent – vytváří MIB pro SNMP  
`/usr/lbin/cmsrvassistd` ... ServiceGuard Service Assistant Daemon – forkuje a spouští skripty v clusteru  
`/usr/lbin/cmtaped` ... ServiceGuard Shared Tape Daemon – dohlíží na sdílené páskové zařízení  
