---
title: AIX - Služby
---

`lssrc -a` ... (list system resource controller) seznam služeb, které běží a neběží  
`refresh -s syslogd` ... znovu načte démona `syslogd`  
`startsrc -l lpd` ... start služby `lpd`  
`stopsrc -s syslogd` ... stop služby  

## /etc/inittab

`chitab` ... změní záznam v inittabu  
`mkitab` ... vytvoří záznam v inittabu  
`rmitab` ... smaže záznam v inittabu  
`telinit n` ... změní runlevel na číslo `n`  

## NFS

`startsrc -g nfs` ... start NFS služby  
`lssrc -g nfs` ... seznam NFS služeb  
`stopsrc` ... stop NFS služeb  
`/etc/services` (`mountd`) ... nastaví privilegovaný port pro `mountd`  
`mknfs` ... make nfs – start NFS  
`rmnfs` ... remove nfs – stop NFS  
`chnfs` ... change nfs – změna nastavení NFS  
`mknfsexp` ... make nfs export  
`mknfsmnt` ... make nfs mount  
`/usr/sbin/mknfsexp -d '/export/mksysb' '-B' -S 'sys' -t 'rw' -h '10.10.20.0/24' -c '10.10.20.0/24' -r '10.10.20.0/24'` ... přidá mountpoint do `/etc/exports`  
`/etc/xtab` ... FS, které jsou namountované na klienty (které používá `nfs.mountd`)  

## Automounter

`automount`  
`stopsrc -s automount`  

## NIS

`chypdom` ... change NIS domain  
`ypset`  

## LDAP

`start-secldapclntd`  
`stop-secldapclntd`  
`restart-secldapclntd`  
`ls-secldapclntd`  

`/etc/security/ldap/ldap.cfg` ... konfigurační soubor LDAP klienta  
`/etc/ldap.conf` ... konfigurační soubor sudoers  

`gsk7cmd -keydb -create -db /usr/ldap/etc/clientkey.kdb -pw PASSWD -type cms` ... vytvoří certifikační soubor s klíčem  
`gsk7cmd -keydb -stashpw -db /usr/ldap/etc/clientkey.kdb -pw PASSWD`  
`gsk7cmd -cert -add -db /usr/ldap/etc/clientkey.kdb -pw PASSWD -file FILE.cer -format ascii -label gsnixldap1 -trust enable` ... přidá certifikát důvěryhodného serveru  
`gsk7cmd -cert -list -db /usr/ldap/etc/clientkey.kdb -pw PASSWD` ... vypíše důvěryhodné servery  

`idsldapsearch -h gsnixldap1 -D "cn=SI4,cn=Clients,ou=unix,ou=SI4,dc=customers,dc=fr,dc=ibm,dc=com" -w PASSWD -p 636 -Z -K /usr/ldap/etc/clientkey.kdb -P PASSWD -s sub -b "" objectclass=*` ... vypíše data z LDAP serveru  
`mksecldap -c -h gsnixldap1,gsnixldap2 -p 389 -a "cn=SI4,cn=Clients,ou=unix,ou=SI4,dc=customers,dc=fr,dc=ibm,dc=com" -p PASSWD -d "cn=aixdata,ou=unix,ou=SI4,dc=customers,dc=fr,dc=ibm,dc=com" -t 60 -A ldap_auth` ... změní nastavení LDAP klienta  

`ibmslapd`  
`mksecldap`  

## DHCP

`startsrc -s dhcpcd`

## NIM

`lsnim` ... (list of Network Installer Manager) vypíše seznam definovaných objektů  
`nimclient` ... klient NIM  
`nim` ... master NIM  
`nimconfig` ... nastavení NIM masteru  

## Listener

`lsnrctl start`  
`lsnrctl stop`  
`lsnrctl stat`  
`ps eaf | grep LISTENER`  

## Oracle

`sqlplus / as sysdba`  
`SQL> startup`  
`sqlplus / as sysdba`  
`SQL> shutdown`  
`ps -ef | grep ora_`  

`sqlplus /as sysdba`  
`SQL> select status, database_status from v$instance ;`

## SAP

**Start:**  
`startsap_argisdb1_00`  
`startsap_argisas1_01`  
**Stop:**  
`stopsap_argisdb1_00`  
`stopsap_argisas1_01`  
**Status:**  
`startsap check`  
**Nastavení a umístění:**  
`/usr/sap/PS1` ... SAP adresář

## munin

Běží na portu 4949  
**Start**  
`/munin/sbin/munin-node config /munin/etc/munin-node.conf`  
**Stop**  
`kill -9 $(ps -aef|grep munin|grep -v grep|awk '{print $2}')`  
**Informace o službě**  
homepage: [http://munin.projects.linpro.no/](http://munin.projects.linpro.no/)

## ESM

**Start:**  
`/esm/esmrc start`  
`/etc/rc.esm`  
**Stop:**  
`/esm/esmrc stop`  
**Status:**  
`/esm/esmrc status`  

## CWS

`hmmon -GQs 1:0` ... informace o zdroji ?

## Audit

**Start:**  
`/usr/sbin/audit start`  
**Stop:**  
`/usr/sbin/audit shutdown`  
**Status:**  
`ps -ef|grep auditbin`  
**Info**  
`audit query` ... ukáže nastavení  
`/etc/security/audit/*` ... konfigurace  
`auditpr < trail` ... vypíše systémové události  
`auditselect -e "event == FILE_Write && date >= 05/03/99" trail | auditpr -h e,l,R,t,c,r,p,P,h,T -v` ... vybere jen eventy `FILE_Write`  

## Proxy - squid

**Start:**  
`echo "/usr/sbin/squid -D >/dev/console 2>&1" | at now`

## pcpmm – testovací software na funkčnost stránek

`/usr/lpp/pcpmm/instance/tecad/etc/pcpmmtecad start` ... spouští nějakou část pcpmm – `tecad_logfile`

## [Accounting](http://docstore.mik.ua/orelly/networking/puis/ch10_02.htm)

**Start/stop**  
`/usr/lib/acct/startup` ... spuštění auditování procesů  
**Configure/info**  
`lastcomm` ... výpis v minulosti spuštěných procesů s časem spuštění  
`acctcom` ... výpis v minulosti spuštěných procesů s informací o využití CPU/paměti  
`/var/adm/pacct` ... datový soubor s informacemi o spuštěných procesech v minulosti  
`/var/adm/acct`  

## RSCT (Reliable Scalable Cluster Technology)

**Start**  
`startsrc -s ctrmc` ... start CSM (Cluster System Management) v `/etc/inittab`  
**Status**  
`lssrc -g rsct`  
`lssrc -g rsct_rm`  
**Zdroje/odkazy**  
REDBOOKS: A Practical Guide for Resource Monitoring and Control (RMC)  
<http://post.doit.wisc.edu/library/aix51/usr/share/man/info/en_US/a_doc_lib/aixbman/rsct/rsct02.htm>  
**Popis součástí**  
**CSM resource managers:**  
`IBM.DMSRM` ... Domain Management System RM (MS) – řídí `IBM.ManagedNode`, `IBM.NodeGroup`, `IBM.NodeAuthentificate`, `IBM.DmsCtrl`  
`IBM.HWCTRLRM` ... Hardware Control RM (MS)  
`IBM.CSMAgentRM` ... CSM Client Resource Agent RM (Nodes)  
**Reacting to events**  
`IBM.ERRM` ... Event Response RM  
`IBM.ServiceRM` ... Service RM  
**Monitoring data**  
`IBM.FSRM` ... Filesystem RM  
`IBM.HostRM` ... Host RM (Lazy daemon)  
`IBM.SensorRM` ... Sensor RM  
`IBM.WLM` ... Workload Manager RM  
**Logging**  
`IBM.AuditRM` ... Audit Log RM  
**Further resource managers**  
`IBM.ConfigRM` ... Configuration RM  
**Nezařazené**  
`IBM.DRM` ... (Lazy daemon)  

## Ostatní

[SNA/Communications Server](http://www-01.ibm.com/software/network/commserver/aix/library/publications.html)
