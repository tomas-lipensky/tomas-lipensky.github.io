---
title: Solaris – Síť, nastavení sítě
---

## Nastavení sítě

/etc/hostname*
/etc/nodename
`/etc/inet/hosts` ... (`IP name [loghost]`) Pokud je poznámka loghost, syslogd posílá události na tento server
/etc/inet/*
/etc/defaultrouter
/etc/defaultdomain
`/etc/nsswitch.conf` ... nastavení name service
`ifconfig` ... ukáže, změní nastavení síťové karty
`ndd` ... parametry jádra
`if_mpadm` ... práce s multipath

## zkoumání sítě

`/etc/nodename`, `/etc/hosts/` `/etc/hostname.*` `/etc/net/*/hosts`
`/etc/services`, `/etc/protocols`
`snoop` ... poslouchání na síťové kartě
`netstat` ... síťový status a statistiky
