---
title: LINUX - Sítě, síťové nastavení
---

## Konfigurační soubory

`/etc/sysconfig/network/`[`ifcfg*`](etc-ifcfg)  
`/etc/sysconfig/network/config`  
`/etc/hosts`  
`/etc/resolv.conf` (8.8.8.8 - Google DNS, 208.67.222.222, 208.67.222.220 - OpenDNS)  
`/etc/nsswitch.conf` ... nastavení Name Service Switch - odkud se překládají adresy na IP atd.  
`/etc/modprobe.conf` ... konfigurace modulů včetně tg3 - modul síťové karty  
`/etc/rc.d/rc.local` ... spuštění sítě po startu  
`echo -e "alias net-pf-10 off\nalias ipv6 off" > /etc/modprobe.conf` ... zakáže používání IPv6  
`/etc/network/interfaces` ... nové nastavení sítě (Ubuntu 18.04)  
`/etc/netplan` ... nastavení síťových karet  
[`systemd-resolve`](https://wiki.archlinux.org/index.php/Systemd-resolved)` --set-domain=home.local -i vpn0` ... nastavení domény pomocí systemd-resolve  
`systemd-resolve --status` ... stav  
`systemd-resolve --set-dns=10.0.0.138 -i wlp2s0` ... nastavení DNS  
`/etc/systemd/network/soubor1`  

```conf
[Match]
Name=enp0s4

[Network]
DHCP=yes
DNS=192.168.1.1
```

`sudo systemctl restart systemd-resolved` ... restartování démona  

## Nastavení síťového provozu

`ifconfig -a` ... ukáže všechny síťové karty včetně nastavení adres  
`ip a l` ... ukáže všechny síťové karty včetně nastavení adres  
`ifconfig eth0 192.168.1.1 netmask 255.255.255.0`  
`ifconfig eth1 10.1.1.1 netmask 255.255.255.0`  
`ifconfig eth0 del 1.2.3.4/24`  
`ifconfig eth0 hw ether 00:11:22:33:44:55` ... nastaví MAC adresu síťové karty  
`ethtool eth0` ... ukáže parametry síťovky  
`mii-tool -v eth0` ... ukáže parametry síťové karty  
`mii-tool -F 100baseTx-FD eth0` ... nastavení full duplexu  
`ethtool -s eth0 autoneg off duplex full` ... nastavení full duplexu  
`ifdown eth0; ifup eth0` ... restart síťovky  
`sysctl -a|grep eth0` ... nastavení parametrů jádra  
`sysctl -p` ... načte nastavení sítě z /etc/sysctl.conf  
`route add default gw 1.2.3.4` ... přidá do routovací tabulky výchozí gw 1.2.3.4  
`route add -net 192.168.37.0 netmask 255.255.255.0 gw 192.168.2.101`  
`route add 192.168.37.141 gw 192.168.2.101`  
`ip addr show` ... ukáže nastavení síťových karet  
`ip a l` ... seznam síťových karet a jejich nastavení  
`ip addr add 192.168.2.1/24 dev eth0` ... nastaví síťovou kartu  
`ip addr add 192.168.3.1/24 brd + dev eth0` ... druhá síťová adresa pro síťovku  
`ip a del 192.168.3.1/24 dev eth0` ... Odebere síťovou adresu  
`ip addr flush dev eth0` ... vynulování nastavení síťovky  
`ip link set dev eth0 up` ... aktivuje síťovou kartu - virtuálně připojí na síťové vrstvě  
`ip l set eth0 down` ... deaktivuje síťovou kartu - virtuálně odpojí na síťové vrstvě  
`ip neigh show` ... ukáže sousedy (jako arp -a)  
`ip route add`  
`ip route list` (`ip route show`)  
`ip r l` (`ip r s`) ... seznam routovací tabulky  
`ip route add default via 192.168.0.254`  
`ip route add 129.39.133.132/32 via 62.187.136.32`  
`/sbin/ip route add 192.168.195.160/27 via 192.168.196.1 dev eth2`  
`ipcalc -p 192.168.195.160 255.255.255.224` ... napíše suffix  
`ipcalc -h 10.240.8.4` ... napíše síťové jméno k adrese 10.240.8.4 (použito např. /usr/sbin/dhclient-script)  
`vconfig` ... nastavování virtuálních síťových karet z VIO serveru na P-Series  
`modprobe 8021q` ... povolení VLAN  
`setup` ... RedHat, Fedora atd. konfigurační textový agent  

## Bezdrátová zařízení

`rfkill list all` ... ukáže síťová zařízení a jejich stav - vypnuto/zapnuto  

## Bezdrátová síť

`aircrack-ng BIT.ivs` ... vypočítá WEP nebo WPA klíč ze stopy sítě v souboru BIT.ivs  
`airodump-ng` ... ukládá pakety, které odposlechne bezdrátová síťová karta ve vzduchu  
`airodump-ng wlan0 -w BIT --channel 4` ... ukládá pakety do souboru BIT  
`aireplay-ng` ... vysílá pakety za účelem získání stopy síťového provozu na možné vypočítání klíče  
`iwconfig wlan0 up` ... povolí wifi kartu  
`iwconfig wlan0 mode managed key 11111111` ... nastaví hodnotu 64bitového WEP klíče a nastavení karty jako klienta  
`iwconfig wlan0 key 1111-1111-1111-1111` ... nastaví hodnotu 128bitového WEP klíče  
`iwconfig wlan0 essid "ESSID"` ... povel k připojení k síti ESSID  
`iwconfig wlan0 mode master` ... Nastavení karty jako access pointu  
`iwconfig wlan0 mode managed` ... nastavení karty jako klienta  
`iwconfig wlan0 rate 11M` ... nastaví rychlost karty  
`iwconfig wlan0 channel 2` ... nastaví kanál, na kterém bude pracovat  
`iwconfig wlan0 freq 2.422G` ... nastaví kmitočet - každému kanálu odpovídá frekvence  
`iwconfig wlan0 commit` ... u některých WiFi karet je třeba tímto příkazem odeslat nastavení  
`iwpriv` ... nastavení parametrů WiFi karty, pokud to dovoluje  
`iwlist` ... listuje parametry WiFi karty, prohledává sítě okolo a ukazuje zařízení připojené k WiFi  
`iwlist wlan0 scan` ... vylistuje sítě v okolí  
`iwlist wlan0 frequency` ... vylistuje seznam frekvencí a kanálů, které karta podporuje  
`iwspy wlan0` ... pokud to karta podporuje, tímto získáváte statistiky z provozu WiFi sítě  
`kismet` ... detektor sítí, odposlechávač a detektor napadání v 802.11 bezdrátových sítích

### WiFi nastavení pomocí příkazu

`ifconfig wlan0`  
`iwlist wlan0 scan`  
`iwconfig wlan0 essid NETWORK_ID key WIRELESS_KEY`  
`dhclient wlan0`  

### WiFi [router](http://www.linuxreaders.com/2011/02/16/ubuntu-fedora-box-as-wifi-router/)

`yum install` [`hostapd`](http://wireless.kernel.org/en/users/Documentation/hostapd) `-y`  
`vi /etc/hostapd/hostapd.conf`:

```
# Customize these for your local configuration...
interface=wlan0
hw_mode=g
channel=6
ssid=LinuxReaders
 
macaddr_acl=0
auth_algs=1
ignore_broadcast_ssid=0
wpa=3
wpa_passphrase=linuxreaderscom
wpa_key_mgmt=WPA-PSK
wpa_pairwise=TKIP
rsn_pairwise=CCMP
```

`chkconfig hostapd on`  
`service hostapd restart`  
`ifconfig wlan0 192.168.9.1 netmask 255.255.255.0`  
`echo 1 > /proc/sys/net/ipv4/ip_forward`  
`/sbin/iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE`  

## Modem a GPRS/EDGE/4G připojení

`pppd call XXX` ... iniciuje spojení s GPRS operátorem nastaveným v [/etc/ppp/peers/xxx](etc-ppp-peers-XXX)  
[`/etc/chatscripts/xxx`](etc-chatscripts-xxx) ... [AT příkazy](at.html) pro komunikaci s modemem, na který se odkazuje /etc/ppp/peers/xxx  
[`/etc/ppp/chap-secrets`](etc-ppp-chap-secrets) ... autentifikační údaje pro pppd  
`killall -HUP pppd` ... ukončí spojení s operátorem a ukončí pppd  

## DNS over TLS/HTTPS

[`apt install stubby`](https://www.linuxbabe.com/ubuntu/ubuntu-stubby-dns-over-tls) ... Stubby, služba pro přenos DNS over TLS, v novějších verzích DNS-over-HTTPS  
`/etc/systemd/resolved.conf` ... nativní cesta systemd-resolved na používání DNSSEC a DNS-over-TLS  

## Etherchannel = bonding

`echo -e "alias bond0 bonding\noptions bond0 mode=active-backup arp_interval=1000\narp_ip_target=9.156.175.1,9.156.175.8 primary eth0 arp_validate=all" >> /etc/modprobe.conf`  
`cat /etc/sysconfig/network-scripts/ifcfg-bond0`

```
device=bond0
BOOTPROTO=static
BROADCAST=9.33.5.255
IPADDR=9.33.5.3
NETMASK=255.255.255.0
NETWORK=9.33.5.0
ONBOOT=yes
GATEWAY=9.3.5.1
```

`cat /etc/sysconfig/network-scripts/ifcfg-eth0`

```
DEVICE=eth0
BOOTPROTO=none
ONBOOT=yes
MASTER=bond0
SLAVE=yes
USERCTL=no
```

stejně pro eth1  
`cat /proc/net/bonding/bond0`  

## Testování provozu, prohlížení sítě, ...

`dig www.domena.cz` ... provádí name resolving - překlady IP adres a jmen, dělá dotazy na DNS server  
`host www.domena.cz`  
`lsof -i` ... ukáže otevřené porty  
`lsof -i:8080` ... ukáže, který proces používá port 8080  
`nepim` ... (www.nongnu.org/nepim) test síťového provozu, stroj 1  
`nepim -c 192.168.1.1 -d -u` ... stroj 2, (-u UDP provoz)  
`netstat` ... síťové informace a statistiky  
`netstat -pant` ... ukáže na kterém portu běží jaké služby  
`netstat -tupnl` ... otestuje, které porty jsou otevřené na tomto serveru  
`netstat -i -e` ... výpis IP adres všech zařízení  
`netstat -p` ... ukáže, které procesy používají síť  
`nmap -p0-65535 a.b.com` ... otestování vzdálených portů 0-65535 na serveru a.b.com, zda jsou otevřené  
`nmap -sP 192.168.0.*` ... prohledá zadané adresy, zkoumá, které adresy běží  
`nmap server.com` ... otestuje, které porty jsou otevřené  
`nslookup www.domena.cz` ... provede name resolving, ukazuje informace o DNS atd., jako dig  
`nslookup -debug www.domena.com` ... detailní informace, včetně TTL a master DNS (owner)  
`nslookup -type=CNAME www.domena.com` ... ukáže typ CNAME, alternativně A, TXT, SOA, MX, atd.  
`ping`  
`rpcinfo -p localhost` ... otevřené porty přes rpc  
`ssldump -i any port 443 and host 9.220.24.160` ... ukáže SSL komunikaci (handshake atd.)  
[`strace`](https://en.wikipedia.org/wiki/Strace)` -e trace=read,write -e read=29,30 -e write=29,30 -p 12343` ... směruje čtení/zápis na socketu (pid 12343, socket 29,30)  
[`tcpdump`](../www/network_flow.html#tcpdump) ... odposlechávač paketů  
[`tcpdump`](https://www.rationallyparanoid.com/articles/tcpdump.html)` -n -i any src host 1.2.3.4 and dst net 10.1.2.0/24 and port 80` ... na všech zařízeních (-i any) ukáž pakety (IP a číslo portu: -n) z IP adresy 1.2.3.4 na síť 10.1.2.0/24, port 80  
`tracepath` ... ukáže cestu paketu jako traceroute  
`traceroute`  
`tshark -ni eth0 -R "tcp.srcport eq 110 or tcp.dstport eq 110"` ... (balíček wireshark) zobrazuje obsah paketů, které jdou na port nebo z portu 110  

## IPv6

[IPv6](http://tldp.org/HOWTO/html_single/Linux+IPv6-HOWTO/)

`host -t AAAA www.seznam.cz`  
`ifconfig eth0 inet6 add 2001:0db8:0:f101::1/64` ... přidá IPv6 adresu síťové kartě  
`ifconfig eth0 inet6 del 2001:0db8:0:f101::1/64`  
`ip6tables` ... (balíček iptables_ipv6)  
`ip -6 addr show` ... ukáže IPv6 adresu síťových karet  
`ip -6 addr add 2001:0db8:0:f101::1/64 dev eth0` ... konfigurování IP adresy  
`ip -6 addr del 2001:0db8:0:f101::1/64 dev eth0`  
`ip -6 tunnel show` ... ukáže IPv6 tunely  
`ip -6 route list`  
`ip -6 r add default dev eth0`  
`ip tunnel add sit1 mode sit ttl 10 remote 1.2.3.4 local 1.3.2.4` ... 4to6 tunel  
`ip link set dev sit1 up` ... 4to6 tunel  
`ip -6 route add <prefixtoroute1> dev sit1 metric 1` ... 4to6 tunel  
`ip tunnel add tun6to4 mode sit ttl 10 remote any local 1.2.3.4` ... 6to4 tunel  
`ip link set dev tun6to4 up` ... 6to4 tunel  
`ip -6 addr add <local6to4address>/16 dev tun6to4` ... 6to4 tunel  
`ip -6 route add 2000::/3 via ::192.88.99.1 dev tun6to4 metric 1` ... 6to4 tunel  
`ping6 -c1 ::1 -I lo`  
`ping6 -I eth0 fe80::8cda:24ff:fe62:786c` ... ping6 musí vždy obsahovat zařízení, ze kterého pingujeme  
`route -A inet6`  
`ssh -6 ::1%lo` ... SSH připojení  
`tcpdump -t -n -i eth0 -s 512 -vv ip6 or proto ipv6`  
`traceroute6`  
`tracepath6`  

## NAT

[NAT](http://how-to.wikia.com/wiki/How_to_set_up_a_NAT_router_on_a_Linux-based_computer) routování

`echo 1 > /proc/sys/net/ipv4/ip_forward` ... povolení přesměrování síťového toku z jedné síťovky na druhou  
`iptables -A FORWARD -i $EXTIF -o $INTIF -j ACCEPT` ... přesměrování síťového toku z jedné síťovky na druhou  
`iptables -A FORWARD -i $INTIF -o $EXTIF -j ACCEPT` ... přesměrování síťového toku z jedné síťovky na druhou  
`route add default gw 123.45.67.123 dev eth1`  
`route add -net 192.168.0.0/24 dev eth0`  
`iptables -t nat -A POSTROUTING -o eth1 -j MASQUERADE`  
`iptables -t nat -D PREROUTING 3` ... smaže 3. prerouting pravidlo  

**1:1 NAT:**  
`iptables -t nat -A PREROUTING -d 192.168.3.1 -j DNAT --to 172.16.1.131`  
NAT 1:1 - přesměrování paketů:  
`iptables -t nat -A PREROUTING -i eth1 --source 9.158.168.221 -p tcp --dport 22 -j DNAT --to-destination 192.168.2.8:22` ... přicházející pakety z IP přesměruj na 192.168.2.8, port 22  
`iptables -t nat -A POSTROUTING -o eth1 --source 192.168.2.8 -j SNAT --to-source 9.158.168.221` ... vracící se pakety z 192.168.2.8 pošli zpět na IP 9.158.168.221  
1.--  
`iptables -t nat -I POSTROUTING -s 192.168.56.102 -j SNAT --to-source 9.158.161.207`  
`iptables -t nat -I PREROUTING -d 9.158.161.207 -j DNAT --to 192.168.56.102`  
`iptables -vnL -t nat` ... ukáže natovací tabulku a statistiku paketů k jednotlivým pravidlům  

## Jádro a ovladače zařízení pro síťová zařízení

`ethtool` ... nastavení síťové karty  
`sysctl -a` ... vypíše parametry jádra síťového nastavení  
`sysctl` ... mění a vypisuje síťové parametry jádra  
[brctl](http://www.linuxfoundation.org/collaborate/workgroups/networking/bridge) ... Virtuální switch v Linuxu. Konfigurace v jádru: networking - 802.1d Ethernet Bridging (balíček bridge-utils)  
[brctl](http://www.virtualize.cz/index.php?title=Linux_bridge&oldid=450) addbr AAA ... vytvoří nový bridge AAA  
`brctl delbr AAA` ... smaže existující bridge AAA  
`brctl addif AAA eth0` ... přidá síťovou kartu do bridge AAA  
`brctl delif AAA eth0` ... odebere síťovou kartu eth0 z bridge AAA  
`brctl show` ... ukáže nastavení bridgů  
`brctl showmacs` ... ukáže MAC adresy  
`ip l s AAA up` ... aktivuje bridge AAA  
`dhclient AAA` ... získá IP z DHCP serveru  
`ip addr add 10.1.1.18/16 brd + dev br0` ... manuální nastavení IP  
`tunctl -t tap0 -u user` ... vytvoří virtuální síťovou kartu  
`ip l s tap0 up` ... aktivuje síťovou kartu  
`brctl addif br0 tap0` ... přidá tap0 do bridge br0  

## Bezpečnost - Firewall

`.rhosts`  

## Povolení/zákaz přístupu tcp_wrappers

`/etc/hosts.allow`  
`/etc/hosts.deny`  
`ldd /usr/sbin/sshd | grep libwrap` ... zjistí, zda služba lze blokovat přes hosts.deny/allow  

### Firewall filtry - iptables

`iptables --list` ... ukáže filtry  
`iptables -L INPUT` ... ukáže filtry pro příchozí pakety  
`iptables -nvL --line-numbers` ... ukáže všechny záznamy v tabulce s čísly pravidel a počty paketů  
`iptables -A INPUT -j LOG` ... zapne protokolování paketů do /var/log/messages  
`iptables -A INPUT -j REJECT` ... odmítne všechny ostatní pakety  
`iptables -t filter -A INPUT -p tcp -s 192.168.0.1 -i eth0 -j DROP` ... přidá na konec pravidlo: zahodit tcp pakety, které přicházejí kartou eth0 z IP adresy 192.168.0.1  
`iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT` ... přijme všechny pakety se stavem ESTABLISHED a RELATED  
`iptables -I INPUT 3 -s 127.0.0.1 --sport 23: -i lo -j ACCEPT` ... vloží na 3. pozici pravidlo: přijmout pakety z IP adresy 127.0.0.1 z loopback a jdoucí z portu 23 a více  
`iptables -I INPUT ! -d 127.0.0.2 -j ACCEPT` ... vloží jako první pravidlo: přijmout pakety kromě na IP adresu 127.0.0.2  
`iptables -D INPUT 1` ... smaže první pravidlo z příchozích filtrů  
`iptables -Z INPUT` ... vynuluje počítadla paketů  
`iptables -N MOJE` ... vytvoří nový seznam pravidel s názvem MOJE  
`iptables -X MOJE` ... smaže seznam pravidel s názvem MOJE  
`iptables -A INPUT -j MOJE` ... na konec pravidel INPUT přidá pravidla MOJE  
`iptables -t nat -F POSTROUTING` ... smaže všechna pravidla z NATovací tabulky POSTROUTING  
`iptables -L -t nat` ... ukáže natovací tabulku  
`iptables --list PREROUTING -t nat` ... ukáže nat tabulku  
`iptables -L -t mangle` ... ukáže mangle tabulku  
`/sbin/iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -j SNAT --to-source 4.3.2.1` ... vše, co přijde ze sítě 192.168.1.0/24, změní source adresu na 4.3.2.1  
`iptables-save >> iptables.cfg` ... uloží nastavení do souboru  
`iptables-restore < iptables.cfg` ... načte nastavení ze souboru  
[`firewall-cmd`](https://www.certdepot.net/rhel7-get-started-firewalld/)` --state` ... stav firewallu v novém RH/F  
`firewall-cmd --get-active-zones`  
`firewall-cmd --zone=dmz --add-port=2888/tcp --permanent`  
`firewall-cmd --reload`  
`ufw allow 22` ... povolí port ssh v UFW  
`systemctl stop ufw.service` ... vypne Ubuntu Firewall  

## Programy a nástroje pro komunikaci

### telnet

`curl telnet://1.2.3.4:port` ... telnet připojení  
`telnet 1.2.3.4 80`  
`nc 1.2.3.4 80`  
`cat < /dev/tcp/127.0.0.1/22` ... otevření spojení bez síťových nástrojů  
`(echo > /dev/tcp/skinner/22) >/dev/null 2>&1 && echo "It's up" || echo "It's down"` ... zjištění, zda je port otevřený  

### http/https

`wget` ... stahování www a ftp do souboru  
`curl` ... pokročilejší stahování www a ftp do souboru  
`lynx`, `links`, `w3m` ... textoví w3 klienti  

### ssh

`ssh` ... připojení ke vzdálenému počítači pomocí Secure Shell na port 22  
[`~/.ssh/config`](config.txt) ... uživatelské nastavení ssh  

### ssl

Ochrana proti "man in the middle" útokům - šifrování dat

`openssl` ... [Více na Linux - služby - apache2](http://tomas.lipensky.cz/linux/services.html#httpd)  
`openssl s_client -connect bart.math.muni.cz:21` ... otestuje, zda běží openssl na daném portu  

### Pošta POP3, IMAP

`mutt`, `pine` ... textoví smtp/pop3 klienti  
`fetchmail -u <username> -a -p POP3 --bsmtp temp.txt <server>.com` ... stáhne maily ze smtp serveru do souboru  

### [socks](http://en.wikipedia.org/wiki/SOCKS)

[transocks](http://transocks.sourceforge.net/) ... přesměrování části síťového provozu přes socks  
[transocks_ev](http://oss.tiggerswelt.net/transocks_ev/) ... přesměrování části síťového provozu přes socks(+ [instalace](http://board.raidrush.ws/showthread.php?t=637066))  
`tsocks` = `toxsocks` ... přesměrování části provozu přes socks  
`connect-proxy` ... otevře spojení přes socks server  
`proxychains telnet server.com` ... otevře spojení přes libovolný počet proxy serverů nastavených v /etc/proxychains.conf. Příklady [Volně dostupných proxy serverů](http://aliveproxy.com/proxy-list-port-8080/)  

### COM, LPT komunikace

`rx` ... přijímá soubory pod protokolem x(z,y)modem  
`minicom` ... ovládání a komunikace přes porty

### WiFi

[WICD](http://wicd.sourceforge.net/) - správce WiFi připojení  

### Ostatní síťové nástroje

`rsync` ... přenos velkých objemů dat  
`rdist` ... synchronizace souborů na různých serverech  
`telnet` ... tcp připojení na telnet server nebo na jakýkoli port  
`nc` ... netcat vytváření tcp/udp spojení na porty, čtení, zápis - viz [UNIX-Příkazy](http://tomas.lipensky.cz/unix/commands.html)  
`whois seznam.cz` ... informace o doméně z whois serveru  

## Network manager

`/etc/NetworkManager/dispatcher.d` ... konfigurace akcí Network Manageru  
[`nmcli`](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Networking_Guide/sec-Using_the_NetworkManager_Command_Line_Tool_nmcli.html)` nm wifi on` ... zapne WiFi v Network Manageru  
`nmcli dev wifi list` ... seznam wifi sítí  
`nmcli c show` ... seznam síťových karet, i virtuálních  
`nmcli c modify "Wired connection 1" ipv4.dns-search "example.com, priklad.cz"` ... nastaví DNS  
`nmcli c modify "vpn1" ipv4.dns 10.20.30.40` ... nastaví DNS  
`nmcli c down "Wired connection 1" && nmcli c up "Wired connection 1"` ... restartuje kartu  
`nm-applet --sm-disable` ... spustí Network Manager applet  

## Windows remoting

`remmina` ... připojení ke vzdálené ploše  
`rdesktop` ... připojení ke vzdálené ploše  
`dir \\tsclient\Downloads` ... přístup ke sdílenému adresáři (tsclient = Terminal Server client)
