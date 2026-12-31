---
title: HP-UX - Nastavení sítě
---

## Balíčky pro síť

`swlist -l product Networking` ... seznam balíčků pro síť  
`swlist -l bundle | grep HW=` ... seznam balíčků pro podporu síťových karet  
`swlist TOUR` ... podpora IPv6 v 11i v1 a nižších  

## Start sítě

`/sbin/init.d/hostname` – `/etc/rc.config.d/netconf` ... hostname  
`/sbin/init.d/hpbtlan` – `/etc/rc.config.d/hpbtlanconf` ... nastavení link layer pro síťové karty s ovladačem `hpbtlan`  
`/sbin/init.d/hpgelan` – `/etc/rc.config.d/hpgelanconf` ... nastavení link layer pro síťové karty s ovladačem `hpgelan`  
`/sbin/init.d/hpietrer` – `/etc/rc.config.d/hpietrerconf` ... nastavení link layer pro síťové karty s ovladačem `hpietrer`  
`/sbin/init.d/hpigelan` – `/etc/rc.config.d/hpigelanconf` ... nastavení link layer pro síťové karty s ovladačem `hpigelan`  
`/sbin/init.d/net` – `/etc/rc.config.d/netconf`, `/etc/rc.config.d/nddconf` ... nastavení network layer – IP adresy atd.  
`/sbin/init.d/net-ipv6` – `/etc/rc.config.d/netconf-ipv6` ... nastavení network layer – IPv6 adresy atd.  

## Fyzická síťová zařízení a nastavení 2. síťové vrstvy - link

`ioscan -fC lan` ... seznam síťových adaptérů v serveru, včetně HW cest, ovladačů a názvů DSF atd.  
`ll /dev/dlpi*` ... seznam DSF potřebných pro diagnostické nástroje (`linkloop`, `lanadmin`)  
`insf -d dlpi -e` ... znovuvytvoření DSF  

`lanscan` ... seznam síťových karet, jejich MAC, ovladače atd.  
`lanadmin` ... konfigurace parametrů 2. síťové vrstvy pro síťové adaptéry na HP < 11i v3  
`lanadmin -a 0` ... ukáže MAC adresu 1. síťové karty  
`lanadmin -A 0x080009CCCCCC 0` ... nastaví MAC adresu první síťové karty na 08:00:09:CC:CC:CC  
`lanadmin -X 100FD 0` ... nastaví rychlost první síťové karty na 100 Mb/s a Full-Duplex  
`lanadmin -X auto_on 1` ... nastaví autonegotiation  
`lanadmin -x 1` ... ukáže nastavenou rychlost pro 2. síťovou kartu  
`lanadmin -r 0` ... resetne síťovou kartu  
`lanadmin -c 1` ... vynuluje počítadla link layer  
`lanadmin -g 1` ... ukáže statistiky link layer vrstvy pro 2. síťovku  
`nwmgr` ... náhrada `lanscan`, `lanadmin` a `linkloop` v HP-UX 11i v3 – seznam síťových karet, jejich MAC, ovladače atd.  
`nwmgr --get --attribute all -c lan0` ... ukáže veškeré nastavení spojové vrstvy 1. síťové karty  
`nwmgr --get --attribute speed,mac -c lan0` ... ukáže nastavení MAC a rychlost 1. síťové karty  
`nwmgr --set attribute all --from default -c lan0` ... nastaví defaultní nastavení pro 1. síťovou kartu  
`nwmgr --set attribute speed=100fd -c lan0` ... nastaví rychlost první síťové karty na 100 Mb/s a Full-Duplex  
`nwmgr --set attribute all --sa --from current -c lan0` ... uloží aktuální nastavení síťové karty do `/etc/rc.config.d/`, po restartu nastavení nezmizí  
`nwmgr --reset -c lan0` ... resetne síťovou kartu  
`nwmgr --diagnose --attribute dest=0x0060b007c179 -c lan0` ... test konektivity na 2. síťové vrstvě (link state) s jiným síťovým zařízením s MAC `0x0060b007c179` (používá IEEE 802.3 testovací rámce)  
`linkloop [ -i N ] 0x0060b007c179` ... test konektivity na 2. síťové vrstvě (link state) s jiným síťovým zařízením s MAC `0x0060b007c179` (používá IEEE 802.3 testovací rámce)  
`ndd` ... parametry síťového nastavení  
`ndd -h` ... ukáže všechny nastavitelné parametry sítě  
`ndd -h ip_forwarding` ... ukáže popis parametru `ip_forwarding`  
`ndd /dev/ip6 ?` ... ukáže volitelné parametry IPv6  
`ndd --get /dev/ip ip_forwarding` ... ukáže nastavení parametru `ip_forwarding`  
`ndd --set /dev/ip ip_forwarding 0` ... změní nastavení `ip_forwarding`  

## Nastavení a informace o 3. síťové vrstvě - network

`ifconfig lanX` ... informace o síťovém zařízení  
`ifconfig lan0 128.1.1.1 netmask 255.255.0.0 up` ... nastaví IP adresu pro síťovou kartu a aktivuje ji  
`ifconfig lan0:1 129.1.1.1 netmask 255.255.0.0 up` ... nastaví alias (multiplexing) pro `lan0`  
`ifconfig lan0:1 0.0.0.0` ... vypne alias  
`ifconfig lan1 plumb` ... umožní používat kartu `lan1` v OS, pokud se nestane automaticky po přidání zařízení  
`ifconfig lan1 unplumb` ... zakáže OS používat síťovou kartu  
`ifconfig lan1 down` ... deaktivuje `lan1`, zakáže provoz  
`ifconfig lan0 inet6 up` ... aktivuje IPv6 pro kartu a nastaví lokální IPv6 adresu  
`ifconfig lan0:1 inet6 3ffe:1111:0000:0000:0230:6eff:fe1e:0ee0/64 up` ... aktivuje alias IPv6 pro kartu `lan0` a nastaví IPv6 adresu s maskou sítě 64 bitů  
`ifconfig snap0:0 130.1.1.1 netmask 255.255.0.0` ... konfigurace 1 síťové karty ne pro IP/Ethernet, ale pro IP/IEEE 802.3 (VLANy)  
`netstat -in` ... seznam síťových zařízení a jejich adres  
`arp -a` ... ukáže ARP tabulku  
`arp -d aaa.com` ... smaže ARP záznam pro adresu `aaa.com`  
`ping 1.2.3.4` ... poslání ICMP Hello na IP `1.2.3.4` na zjištění, zda je dostupný  
`route add host 129.1.1.2 128.1.1.1` ... nastaví cestu na server `129.1.1.2` přes router `128.1.1.1` v routovací (směrovací) tabulce  
`route del host 129.1.1.2 128.1.1.1` ... smaže cestu na server `129.1.1.2` přes router `128.1.1.1` z routovací (směrovací) tabulky  
`route add net 129.1.1.0 netmask 255.255.255.0 129.1.1.1` ... nastaví cestu na síť `129.1.1.0/24` přes router `129.1.1.1`  
`route del net 129.1.1.0 netmask 255.255.255.0 129.1.1.1` ... smaže cestu na síť `129.1.1.0/24` přes router `129.1.1.1`  
`route add default 1.2.3.4` ... přidá defaultní routu. Když jsou 2, tak se distribuuje zátěž  
`route del default 1.2.3.4` ... zruší defaultní routu  
`route -f` ... smaže celou routovací tabulku  
`route inet6 add net 2222::/64 4567::8 1` ... přidá IPv6 routu s hop-countem 1  
`netstat -rn` ... výpis routovací tabulky  
`traceroute 1.2.3.4` ... hledání routerů po cestě k IP `1.2.3.4`  
`nettl` ... trace  
`netfmt` ... trace  
`tcpdump`  
`ethereal`  
`net-snmp`  

## Vyšší síťové vrstvy, služby

`hostname AAA` ... nastaví TCP/IP jméno počítače `AAA`  
`hostname` ... ukáže TCP/IP jméno počítače  
`uname -S AAA` ... nastaví UUCP jméno počítače  
`uname -n` ... ukáže UUCP jméno počítače  
`/etc/hosts`, `/etc/resolv.conf`, `/etc/nsswitch.conf` ... nastavení překladu adres  
`nslookup 1.2.3.4 www.seznam.cz` ... zeptá se na překlad jména `www.seznam.cz` DNS serveru `1.2.3.4`  
`nsquery hosts sanfran.cz.hp.com` ... nástroj na hledání problémů s překladem jmen. Podle `nsswitch` provede dotaz na překlad  
`dig @1.2.3.4 www.seznam.cz` ... zeptá se na překlad jména `www.seznam.cz` DNS serveru `1.2.3.4`  
`dig @1.2.3.4 +short -x 128.1.1.2` ... zeptá se na překlad adresy `128.1.1.2` DNS serveru `1.2.3.4`, kratší výpis  
`landiag`  
`gdc createconf` ... nastavení routovacích služeb  
`grep -il SERVICE /etc/rc.config.d/* /sbin/init.d/*` ... hledání skriptů pro jednotlivé služby (apache, bootp, cde, ...)  
