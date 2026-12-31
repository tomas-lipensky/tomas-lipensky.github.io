---
title: Tomas Lipensky - UNIX - Služby
---

## [ntp](http://www.akadia.com/services/ntp_synchronize.html)

`/usr/sbin/ntpdate -s -b -p 8 -u 129.132.2.21` ... synchronizace času se serverem  
`/etc/ntp.conf` ... nastavení serveru `ntpd`  
`/etc/rc.d/init.d/ntpd start/stop` ... spouštění, zastavování démona `ntpd`  
`ntpq -p` ... seznam serverů  
`ntpdc` ... interaktivní prostředí pro příkazy na `ntpd`  
`ntpdc -c peers` ... seznam klientů
