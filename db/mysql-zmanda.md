---
title: MySQL/MariaDB - Zmanda
---

## Externí odkazy

[Zmanda](http://zmanda.com/backup-mysql.html) - zálohování MySQL - Zmanda Recovery Manager for MySQL  
[Zmanda](http://www.zmanda.com/download-zrmphp) - download komunitní verze

## Instalace

`yum install bsd-mailx, mariadb-client libdbi-perl libxml-parser-perl`  
`adduser --system --group --home="var/lib/mysql" mysql`  
`yum install mysql-zrm`  
`cd /etc/mysql-zrm`  
`mkdir -v backupsetname`  
`cp -vi mysql-zrm.conf backupsetname/`  

Přidáme do mysql serveru uživatele z mysql-zrm.conf:

```sql
GRANT select show vie, create view, insert, update, create, drop, reload, shutdown, alter, super, lock tables, replication silent on *.* to 'backu-user'@'backuphost' identified by 'password';
```

`echo 'supertajneheslo' > /etc/mysql-zrm/.passphrase`  
`chmod 600 /etc/mysql-zrm/.passphrase`  
`mkdir -v /root/.gnupg`  
`chmod -v 700 /root/.gnupg`

## Konfigurace

`/etc/mysql-zrm/*/mysql-zrm.conf`

## Start/stop/status

`mysql-zrm-scheduler --backup-set backupsetname --backup-level 0 --interval daily --start-time 01:00` ... denní spuštění  
`mysql-zrm-scheduler --query` ... ukáže naplánování záloh

## Zálaha, zobrazení záloh a obnova

`mysql-zrm-scheduler --backup-set backupsetname --backup-level 0 --now` ... okamžité spuštění backupu  
`mysql-zrm verify-backup --backup-set backupsetname` ... zkontroluje zálohu  
`mysql-zrm-reporter --show backup-performance-info` ... ukáže poslední zálohu  
`mysql-zrm-reporter --show restore-info --where backup-set=backupsetname` ... ukáže info potřebné pro obnovu  
`mysql-zrm-restore --backup-set backupsetname --source-directory /var/log/mysql-zrm/20120303121212` ... provede obnovení dat ze zálohy
