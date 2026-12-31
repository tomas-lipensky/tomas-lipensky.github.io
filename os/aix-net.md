---
title: AIX - síťové nastavení, TCP/IP
---

## Info

`arp testhost` ... ukáže ARP záznam pro `testhost`  
`dig -x 10.217.1.206` ... přeloží IP na jméno  
`entstat -d ent7` ... statistiky hardwarové karty `ent7`  
`hostid`  
`hostname` ... jméno serveru, změna jména  
`entstat -d en1` ... statistiky a nastavení karty `en1`  
`entstat -d ent1 | grep -i link` ... zjistí připojení síťového kabelu do jiného zařízení  
`entstat -d ent1 | grep -i "Logical Port Number"` ... vypíše u HEA (IVE) integrované síťové karty logické číslo portu  
`ifconfig -a` ... seznam síťových zařízení a jejich síťové nastavení a stav  
`lsattr -El inet0` ... nastavení internetu – routování, IP adresa atd.  
`lsattr -El eth0` ... nastavení ovladače 1. síťové karty (IP adresa, podsíť, routování, ...)  
`lsattr -El en0` ... nastavení fyzického síťového zařízení  
`lscfg -vl en0` ... informace o vitálních datech zařízení – sériové číslo, umístění atd.  
`lsdev -l ent1 -F physloc` ... vypíše fyzické umístění síťové karty  
`lsdev -Cc if` ... seznam síťových karet v systému  
`lsfilt` ... ukáže IP filtry  
`lsof -i` ... otevřené porty  
`lsof -nc midmand` ... ukáže otevřené porty přeložené podle `/etc/services` na `midnamnd`  
`lsof -i tcp:22` ... ukáže, který proces používá port 22  
`lsslot -c slot | grep -i hea` ... vypíše všechny integrované HEA (IVE) síťové karty  
`mktcpip` ... vytvoří IP adresu pro tento počítač  
`netstat` ... network statistics  
`netstat -in` ... MAC adresy karet a jejich adresy  
`netstat -v ent0` ... statistiky karty `ent0`  
`netstat -r` ... routovací tabulka  
`netstat -an|grep LISTEN` ... výpis portů, které naslouchají  
`netstat -an -f inet` ... výpis používaných portů  
`netstat -an | grep 162` ... ukáže, zda je otevřený port 162  
`netstat -Aan; echo "sockinfo f100060000cfd398 tcpcb" | kdb |grep proc` ... ukáže, který program používá daný socket (a port)  
`nslookup testserver` ... přeloží jméno na IP pomocí DNS serveru  
`no` ... (network options) ukazuje a mění nastavení parametrů sítě  
`odmget -q"attribute=route" CuAt` ... permanentní routovací tabulka (uložená v ODM)  
`rmsock f1000500008243b8 tcpcb` ... ukáže, jaký proces používá dané TCP IP (`netstat -Aa`)  
`route get testhost` ... otestuje, přes jakou gateway pošle server paket na server `testhost`  
`rpcinfo -p` ... otevřené porty  
`tcpdump` ... sledování paketů na síťových kartách  
`tcpdump -i en1 -n -T snmp -w /tmp/tcpdump.out udp port 162`  
`tcpdump -i en1 -n -T snmp -r /tmp/tcpdump.out udp port 162 | grep 62.187.136.4`  
`tcpdump -i en0 host 1.2.3.4` ... ukazuje pakety mezi počítačem a adresou `1.2.3.4`  
`traceroute 1.2.3.4`  
`tracert 1.2.3.4`  

## start/stop

`/etc/rc.tcpip` ... spuštění sítě při startu  

## Konfigurace

`chdev -l 'en1' -a alias4=128.0.1.4,255.255.255.0` ... (= `smit inetalias`) přidá alias síťové karty  
`chdev -l 'en1' -a delalias4=128.0.1.4,255.255.255.0` ... (= `smit inetalias`) smaže alias síťové karty  
`chdev -l inet0 -a delroute=net,-netmask,255.255.255.0,62.184.61.0,10.6.11.3` ... smaže permanentně routu  
`chdev -l inet0 -a delroute=net,-netmask,,default,10.6.11.3` ... smaže permanentně výchozí routu  
`chdev -l 'en0' -a alias4='IP','Net Mask'` ... přiřadí aliasovou IP adresu  
`chdev -l 'en0' -a delalias4='IP','Net Mask'` ... odstraní aliasovou IP adresu  
`mktcpip -hostname VIO1 -inetaddr 1.2.3.4 -start -netmask 255.0.0.0 -gateway 1.2.3.1` ... nastaví síťovou konfiguraci  
`chdev -dev en3 -attr netaddr=10.0.0.5 netmask=266.0.0.0 state=up` ... nastaví další síťovou kartu a adresu  
`/etc/resolv.conf` ... nastavení DNS serverů  

## EtherChannel – virtuální adaptér

`lsdev -Cc adapter | grep -i ether` ... virtuální adaptéry  
`lsattr -El ent7` ... parametry virtuálních adaptérů a primární/sekundární karty + ping test  
`lsattr -El ent7` ... parametry EtherChannelu `ent7`  
`entstat -d ent7` ... stav karty (link), statistiky, MAC adresa  
`smitty etherchannel` ... konfigurace EtherChannelu přes smitty  
`chdev -l ent7 -a backup_adapter=ent5` ... změní záložní adaptér pro EtherChannel `ent7`  
`ethchan_config` ... změna dalších parametrů pro EtherChannel  

## connect

`tn` (telnet)  
`ftp`  

## PROXY

```bash
/etc/squid
pdconfig
```

## Překlad adres na IP

`/etc/netsvc.conf` ... pořadí překladu adres – lokální, bind atd.  

## Firewall

`lsfilt -a -v4 -O` ... vypíše pravidla. Pokud neexistuje `/dev/ipsec4_filt`, filtrování paketů není zapnuté  
`smitty ipsec4` ... zapne IPsec – packet filtering  
`xpfilt -v4 -f /tmp/ip_sec/ -l all -r` ... export filtrů  
`impfilt -v4 -f /tmp/ip_sec/` ... import filtrů  
`mkfilt -v4 -u`  
