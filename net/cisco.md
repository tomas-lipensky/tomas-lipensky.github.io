---
title: CISCO
---

## Odkazy

[Cisco IOS](http://www.samuraj-cz.com/serie/cisco-ios/)  
[Počítačové sítě](http://www.samuraj-cz.com/serie/pocitacove-site-computer-networks/)  
[Příprava na CCNA](http://www.samuraj-cz.com/clanek/priprava-na-cisco-ccna/)  
[GNS](http://www.gns3.net/download) – Graphical Network Simulator – grafická simulace sítě, konfigurace routerů  

## Režimy

### Uživatelský režim EXEC

`disconnect 4` ... přeruší telnetové spojení č. 4  
`en` (enable) ... přepnutí do privilegovaného režimu  

`logout` ... odpojení ze systému  
`ping ip 192.168.2.1` ... odešle ping na IP adresu 192.168.2.1  
`resume 4` ... obnoví telnetové spojení č. 4  
`sh arp` ... ukáže tabulku ARP  
`sh cdp neighbors detail` ... ukáže sousedy CDP (Cisco Discovery Protocol) a jejich IP adresy  
`sh cdp traffic`  
`sh cdp entry *`  
`sh controllers s1/0` ... podrobné informace o zařízení Serial 1/0  
`sh flash` ... ukáže obsah flash paměti  

`sh hist` (show history) ... ukáže historii  
`sh hosts` ... ukáže překlady jmen na IP adresy  
`sh int` (show interface) ... seznam adaptérů i s parametry  
`sh ip arp` ... ukáže tabulku ARP  
`sh ip eigrp neighbors` ... ukáže sousedy EIGRP  
`sh ip eigrp topology` ... ukáže topologii EIGRP  
`sh ip ospf` ... ukáže nastavení směrování OSPF  
`sh ip ospf database` ... ukáže databázi routerů v databázi OSPF  
`sh ip ospf interface f0/1` ... ukáže informace OSPF týkající se zařízení FastEthernet0/1  

`sh ip ospf neighbor` ... ukáže sousedy OSPF  
`sh ip protocols` ... informace o zařízeních, trasách atd.  
`sh ip route` ... ukáže směrovací tabulku  
`sh ip route eigrp` ... ukáže směrovací linky EIGRP  
`show ip interface brief`  
`sh memory`  
`sh processes` ... ukáže běžící procesy v zařízení Cisco  
`sh run` (show running-config) ... ukáže aktuální nastavení routeru  
`sh run | begin interface` ... ukáže aktuální nastavení začínající prvním slovem interface  

`sh run | include 1.2.3.4` ... ukáže řádky obsahující text 1.2.3.4  
`sh term` (show terminal) ... ukáže nastavení terminálu  
`sh sessions` ... ukáže všechna připojení ke switchi, Ctrl+Shift+F6 dočasně přeruší spojení, Ctrl+Z spojení ukončí  
`sh start` (show startup-config) ... ukáže spouštěcí nastavení  
`sh users` ... ukáže připojené uživatele  
`sh ver` (show version) ... ukáže verzi IOS, paměť atd.  
`show protocols`  
`telnet 192.168.2.1` ... navázání telnetového spojení  
`terminal history size 25` ... změní historii terminálu  

`traceroute ip 192.168.2.6`  

#### Privilegovaný režim

**vše co v režimu EXEC (normálním režimu) + následující příkazy:**  
`clock set 11:15:11 25 aug 2010` ... nastaví čas a datum  
`clear line 4` ... zruší aktivní linku VTY 4  
`copy run start` ... zkopíruje aktuální konfiguraci do spouštěcí konfigurace  

`conf t` (config terminal) ... přejde do konfiguračního režimu  
`debug all` ... ukazuje všechny události  
`debug eigrp packet` ... ukazuje pakety EIGRP  
`debug interface serial` ... ladí sériové linky  
`debug ip rip` ... ukazuje události RIP, pokud je aktivován režim debug  
`debug ip eigrp`  
`debug ip eigrp packet`  
`debug ip eigrp notification` ... ukazuje změny EIGRP  
`debug ip ospf packet`  

`debug ip ospf hello`  
`debug ip ospf adjacency`  
`del nvram:start-config`  
`del vlan.dat` ... smaže u switche informace o VLAN  
`dir nvram:`  
`dir flash:`  
`disable` ... návrat z privilegovaného režimu  
`reload` ... provede studený restart celého zařízení  
`terminal monitor` ... aktivuje režim debug  

`un all` (undebug all) ... vypne terminal monitor  

#### Konfigurační režim

`banner motd # Ahoj, vítej #` ... nastaví uvítací hlášku  
`boot system tftp` ... nastaví spouštění z TFTP  
`clear counters` ... vynuluje počítadla rozhraní  
`config-register 0x2101` ... změní spouštěcí [registr](registry.html)  

`crypto key generate rsa general-keys modulus 1024` ... vytvoří klíč SSH  
`do show int` ... ukáže rozhraní i z konfiguračního režimu  
`enable password HESLO` ... nastaví heslo HESLO při vstupu do privilegovaného režimu  
`enable secret HESLO` ... nastaví zašifrované heslo HESLO při vstupu do privilegovaného režimu  
`ip domain-name lipensky.cz` ... nastaví jméno domény  
`ip domain-lookup` ... nastaví vyhledávání jména včetně domény  
`ip host R1 1.2.3.4` ... nastaví překlad jmen pro R1  
`ip http server` ... aktivace SDM (Security Device Manager)  
`ip http secure-server` ... aktivace klíče pro SSL spojení  

`ip http authentication local` ... nastaví autentizaci, poté je třeba vytvořit uživatele - username  
`ip name-server 1.2.3.5` ... nastaví adresu serveru DNS  
`ip subnet-zero` ... umožní používat podsítě (pod A, pod B, pod C)  
`ip ssh authentication-retries 2` ... počet pokusů o přihlášení  
`ip ssh time-out 60` ... nastavení časového limitu pro SSH  
`hostname JMENORouteru` ... nastavení výzvy  
`int` (interface) ... nastavení rozhraní  
`int loopback 0` ... spuštění testovacího zařízení loopback  
`int s0/0/0` ... nakonfiguruje sériový port (serial)  

`int s0/0/0; ip address 1.2.3.4 255.255.255.0` ... přiřadí IP adresu a síť  
`int s0/0/0; ip address 1.2.4.4 255.255.255.0 secondary` ... přiřadí druhou IP adresu  
`int s0/0/0; clock rate 1000000` ... nastaví 1000000 b/s  
`int s0/0/0; bandwidth 265000` ... nastavení toku u sériového portu v kilobitech  
`int s0/0/0; delay 300000`  
`int e0/0` ... nastavení Ethernetu 0/0  
`int fa0/0; no shutdown` ... povolí používání portu FastEthernet  
`int fa0/0; description SALES LAN` ... nastavení popisu zařízení FastEthernet 0/0  
`int range f0/3-4` ... nastavení více zařízení najednou  

`line aux; password AUX` ... nastaví heslo AUX při použití portu AUX  
`line console 0; login` ... povolí přihlášení přes konzoli  
`line console 0; password CONSOLE` ... nastaví heslo CONSOLE při přihlášení z portu console  
`line vty 0 1180; transport input ssh telnet` ... nastavení Telnetu a SSH při připojení přes terminál  
`line vty 0 1180; access-class 1 in` ... aktivace ACL pro přístup přes Telnet  
`service password-encryption` ... nastaví šifrování hesel, aby nebyla vidět v sh run  
`no service password-encryption` ... vypne šifrování hesel  
`username cisco privilege 15 password 0 cisco` ... vytvoří uživatele cisco s heslem cisco pro CDP  

## Router – směrovač

### Routing – směrování

**Statické (AD = 1)**  
`ip route 0.0.0.0 0.0.0.0 1.2.3.4; ip classless` ... výchozí trasa  

`ip route 1.2.3.0 255.255.255.0 1.2.3.4` ... konfigurace statické trasy pro síť 1.2.3.0/24 přes router 1.2.3.4  
`ip default-network 1.2.3.4; ip classless` ... výchozí trasa  
**EIGRP (AD = 90)**  
`router eigrp 10` ... nastavení směrování EIGRP, AS (autonomous system 10)  
`router eigrp 10; network 10.0.0.0` ... nastaví EIGRP pro síť 10.0.0.0  
`router eigrp 10; passive-interface serial 0/1` ... nastaví sériový port jako pasivní - nevysílá ani nepřijímá data EIGRP  
`router eigrp 10; redistribute rip metric 1000000 20000 255 1 1500` ... redistribuuje RIP tabulku do EIGRP pomocí nadefinované metriky  
`router eigrp 10; maximum-paths 6` ... nastavení maximálního počtu různých cest na 6 ze 4  
`router eigrp 10; metric maximum-hops 140` ... zvýší maximální počet skoků při routování ze 100 na 140  

`router eigrp 10; no auto-summary` ... bez auto-summary (distribuuje podsítě mezi 2 routery)  
`ip summary-address eigrp 10 192.168.10.64 255.255.255.224` ... nastaví podsíť, takže se používají podsítě, ne sítě  
**OSPF (Open Shortest Path First) (AD = 110)**  
`router ospf 1` ... nastavení směrování Open Shortest Path First (číslo procesu 1)  
`router ospf 1; network 10.0.0.0 0.127.255.255 area 0` ... bude se distribuovat síť 10.0.0.0/9 v oblasti 0  
`router ospf 1; area 1 range 192.168.10.64 255.255.255.224` ... nastaví podsíť místo používání celé sítě  
`int s0; ip ospf priority 2` ... změní prioritu zařízení při volbě Designated Router (DR) a Backup DR (BDR)  
**RIP (AD = 120)**  
`router rip` ... nastavování RIP routování  

`router rip; network 10.0.0.0` ... bude se distribuovat síť 10.0.0.0  
`router rip; version 2` ... nastavení RIPv2  
`router rip; redistribute eigrp 10 metric 1` ... redistribuce EIGRP AS 10 do RIP s metrikou 1  
`router rip; passive-interface s0` ... nastaví, že Serial0 nebude vysílat aktualizace, ale pouze přijímat  
`no router rip` ... zakáže RIP  

#### Firewall

**Standardní 1–99, 1300–1999**  
`access-list 10 deny host 172.16.30.2` ... zakáže příchozí pakety z 172.16.30.2  
`access-list 10 deny 172.16.30.3` ... zakáže příchozí pakety z 172.16.30.3  
`access-list 10 deny 172.16.32.0 0.0.15.255` ... zakáže příchozí pakety z 172.16.32.0/20  
`access-list 10 permit any` ... povolí vše  
`access-list 10 permit 0.0.0.0 255.255.255.255` ... povolí vše  
`int Ethernet 0` ... nastavení Ethernetu 0  
`int Ethernet 0; ip access-group 10 out` ... aplikuje pravidlo firewallu 10 na výstup  
**Extended – rozšířený 100–199, 2000–2699**  

`access-list 110 deny tcp any host 1.2.3.4 eq 23 log` ... zakáže pakety odkudkoli na 1.2.3.4 na port 23. Událost se zaznamená  
`access-list 110 permit ip any any` ... povolí vše  
`int fa0/0; ip access-group 110 in` ... aplikuje pravidlo 110 na příchozí pakety  
**Jmenné**  
`ip access-list standard RULE1` ... vytvoří pojmenované pravidlo  
`ip access-list standard RULE1; deny 1.2.3.4` ... zakáže zdrojové pakety z 1.2.3.4  
`ip access-list standard RULE1; permit any` ... povolí ostatní  
`int e3; ip access-group RULE1 out` ... aplikuje pravidlo RULE1 na výstup Ethernet 3  
**Časové**  

`time-range no-http`  
`time-range no-http; periodic weekend 06:00 to 12:00`  
`ip access-list extended Time-http`  
`ip access-list extended Time-http; remark tcp 1.2.3.4 any eq www time-range no-http` ... zaznamená přístupy z 1.2.3.4  
`ip access-list extended Time-http; deny tcp any any eq www time-range no-http`  
`ip access-list extended Time-http; permit ip any any`  
`int e2; ip access-group Time-http in` ... aplikuje pravidlo Time-http na e2  
`do sh access-list` ... ukáže seznam pravidel  
`do sh access-list 10` ... ukáže access-list 10  

`do sh ip access-list`  

#### NAT – Network Address Translation

`ip nat inside source static 10.1.1.1 170.46.2.2` ... nastaví statický NAT  
`int e0; ip address 10.1.1.10 255.255.255.0` ... nastaví adresu  
`int e0; ip nat inside`  
`int s0; ip address 170.46.2.1 255.255.255.0`  

`int s0; ip nat outside`  

`ip nat pool todd 170.168.2.2 170.168.2.254 netmask 255.255.255.0` ... dynamický NAT  
`ip nat inside source list 1 pool todd`  
`access-list 1 permit 10.1.1.0 0.0.0.255`  
`int e0; ip address 10.1.1.10 255.255.255.0`  
`int e0; ip nat inside`  
`int s0; ip address 170.168.2.1 255.255.255.0`  
`int s0; ip nat outside`  

`ip nat pool POOL2 170.168.2.1 170.168.2.1 netmask 255.255.255.0` ... dynamický PAT  
`ip nat inside source list 1 pool POOL2 overload`  
`access-list 1 permit 10.1.1.0 0.0.0.255`  
`int e0; ip address 10.1.1.10 255.255.255.0`  
`int e0; ip nat inside`  
`int s0; ip address 170.168.2.1 255.255.255.0`  
`int s0; ip nat outside`  
`do sh ip nat translations`  

`do debug ip nat`  

#### VLAN na routeru

`int fa0/1` ... nastavení fa0/1  
`int fa0/1; no ip address` ... žádná IP adresa  
`int fa0/1; no shutdown` ... zařízení zapneme  
`int fa0/1; int f0/1.1` ... vytvoříme podrozhraní  

`int fa0/1; int f0/1.1; encapsulation dot1q 10` ... trunk ve standardu 802.1Q  
`int fa0/1; int f0/1.1; ip address 192.168.10.129 255.255.255.240` ... IP adresa podrozhraní  
`int fa0/1; int f0/1.2`  
`int fa0/1; int f0/1.2; encapsulation dot1q 20`  
`int fa0/1; int f0/1.2; ip address 192.168.10.46 255.255.255.240`  

#### WAN

**HDLC (High-Level Data-Link Control protocol)**  
`int s1/0; encapsulation hdlc`  
**PPP**  
`hostname R1`  
`username R2 password HESLO` ... nastaví jméno partnerského routeru a heslo  
`int s0`  
`int s0; encapsulation ppp` ... nastaví zapouzdření paketů typu PPP  
`int s0; ppp authentication chap pap` ... nastaví autentizaci CHAP, pokud ji partner nemá, použije autentizaci PAP  

`debug ppp authentication` ... ukazuje autentizační pakety PPP  
**PPPoE**  
`int f0/0`  
`int f0/0; pppoe enable group global`  
`int f0/0; pppoe-client dial-pool-number 1`  
`int f0/0; ip address negotiated`  
`int f0/0; ppp authentication chap callin`  
`int f0/0; ppp chap hostname R2`  
`int f0/0; ppp chap password 0 HESLO`  

**Frame Relay – jedno zařízení**  
`int s0`  
`int s0; encapsulation frame-relay ietf` ... nastaví zapouzdření paketů Frame Relay (IETF, když partner není Cisco)  
`int s0; frame-relay interface-dlci 101` ... nastaví DLCI (data link connection identifiers) na 101  
`int s0; frame-relay lmi-type cisco` ... nastaví LMI (Local Management Interface) na Cisco  
`do sh frame pvc`  
`do sh frame lmi` ... statistiky LMI  
`do sh frame map`  
`do debug frame-relay lmi`  

**Frame Relay - více zařízení (podrozhraní)**  
`int s0`  
`int s0; encapsulation frame-relay ietf` ... nastaví zapouzdření paketů Frame Relay (IETF, když partner není Cisco)  
`int s0; int s0.16 point-to-point` ... nastaví podrozhraní  
`int s0; int s0.16 point-to-point; ip address 1.2.3.4 255.255.255.0` ... nastaví IP adresu  
`int s0; int s0.16 point-to-point; frame-relay interface-dlci 16` ... nastaví DLCI na 16  
`int s0; int s0.16 point-to-point; no ip directed-broadcast`  
`int s0; int s0.104 point-to-point` ... nastaví podrozhraní  
`int s0; int s0.104 point-to-point; ip address 1.2.4.4 255.255.255.0` ... nastaví IP adresu  

`int s0; int s0.104 point-to-point; frame-relay interface-dlci 104` ... nastaví DLCI na 104  
`int s0; int s0.104 point-to-point; no ip directed-broadcast`  
`do sh frame-relay pvc`  
**Frame Relay Switch**  
`frame-relay switching`  
`int s0/0`  
`int s0/0; encapsulation frame-relay`  
`int s0/1`  
`int s0/1; encapsulation frame-relay`  

`int s0/0`  
`int s0/0; frame-relay intf-type dce` ... nastaví zařízení na DCE (Data Communication Equipment)  
`int s0/0; frame-relay route 102 interface Serial0/1 201`  
`int s0/0; clock rate 64000`  
`int s0/1`  
`int s0/1; frame-relay intf-type dce` ... nastaví zařízení na DCE (Data Communication Equipment)  
`int s0/1; frame-relay route 201 interface Serial0/0 102`  
`int s0/1; clock rate 64000`  
**ISDN**  

`(config)# dialer-list 1 protocol ip permit` ... definice datových toků pro ISDN  
`(config)# access-list 1 permit any`  
`(config)# int br0`  
`(config-if)# dialer-group 1` ... aktivace ACL na rozhraní  

## Switch – přepínač

`sh int trunk` ... ukáže všechny trunkové porty  
`sh mac address-table | i Po1` ... ukáže MAC adresy na rozhraní Po1 (Port channel – EtherChannel – agregace)  
`sh mac address-table | i d813` ... ukáže MAC adresu v tabulce, která obsahuje D8:13  
`sh mac address-table` ... ukáže přepínačí tabulku  
`show mac-address-table | include Fa0/16`  
`sh port-security interface f0/6`  
`sh parser macro` ... ukáže definice maker  
`sh parser macro brief` ... ukáže seznam maker  

`sh run int G0/34` ... ukáže aktuální nastavení rozhraní G0/34  
`sh spanning-tree` ... ukáže STP (protokol spanning tree – zabraňuje smyčkám)  
`sh spanning-tree uplinkfast` ... statistiky UplinkFast  
`sh spanning-tree backbonefast` ... statistiky BackboneFast  
`sh vlan 1`  
`sh vlan brief` ... ukáže seznam VLAN  
`sh vtp status` ... ukáže stav VTP  
`ip default-gateway 1.2.3.4` ... nastaví výchozí bránu – pouze pro switch  

### Nastavení portů

`int f0/1` ... nastavení portu FastEthernet0/1  
`int f0/1; switchport port-security mac-address sticky` ... učí se MAC adresy  
`int f0/1; switchport port-security maximum 1` ... maximální počet MAC adres pro port f0/1 je 1  
`int f0/1; switchport port-security violation shutdown` ... v případě porušení pravidel vypne port  
`mac-address-table static aaa.bbbb.cccc vlan 1 int fa0/5` ... nastaví statickou MAC adresu  

### STP – Spanning Tree Protocol

`spanning-tree vlan 1 priority 4096` ... nastaví prioritu switche ve VLAN 1 na 4096 pro volbu kořenového switche  
`spanning-tree vlan 1 root primary` ... nastaví switch jako kořenový switch v STP  
`spanning-tree vlan 2` ... zapne STP pro VLAN 2  
`no spanning-tree vlan 3` ... vypne STP pro VLAN 3  
`spanning-tree mode pvst` ... nastaví režim STP PVST (Per-VLAN Spanning Tree – STP pro jednotlivé VLAN)  

`spanning-tree portfast default` ... nastavení PortFast pro všechny porty  
`int range FastEthernet 0/1 - 13; spanning-tree portfast` ... nastaví PortFast (ne pro switch, ale pro koncové zařízení) na 13 portech FastEthernet  
`int f0/1; spanning-tree uplinkfast` ... při výpadku kořenového portu okamžitě zapne záložní linku – rychlejší konvergence při výpadku jednoho spojení  
`int f0/1; spanning-tree backbonefast` ... rychlejší aktualizace STP při výpadku nepřímého spojení  
`int f0/1; spanning-tree mode rapid-pvst` ... RSTP (802.1w)  
`int f0/1; spanning-tree bpduguard enable` ... hlídá PortFast port – pokud přijde BPDU, port se vypne  
`int f0/1; spanning-tree bpdufilter enable` ... hlídá PortFast port; pokud přijde BPDU, PortFast se na portu vypne  
`int f0/2; spanning-tree port-priority 48` ... nastavení priority portu (podle toho se vybere designated/root port, ostatní jsou non-designated)  
`int f0/2; spanning-tree vlan 3 port-priority 48` ... nastavení priority portu (podle toho se vybere designated/root port, ostatní jsou non-designated) pro VLAN 3  

`int f0/2; spanning-tree guard root` ... nastaví kontrolu kořenového portu. Pokud nový root bridge vynutí změnu na designated, port se zakáže  
`show spanning-tree` ... zobrazí informace o spanning tree pro každou VLAN  
`show spanning-tree vlan 2` ... zobrazí informace o spanning tree pro VLAN 2  
`show spanning-tree uplinkfast`  
`show spanning-tree backbonefast`  
`show spanning-tree summary` ... stručné informace o STP  
`show spanning-tree detail` ... podrobné informace o STP  
`show spanning-tree interface f0/1` ... informace o STP pouze pro dané rozhraní  
`show spanning-tree bridge detail` ... stručný přehled instancí STP  

`int port-channel 1` ... nastaví EtherChannel  
`int port-channel 1; int range f0/1-2` ... nastaví f0/1 a f0/2 na EtherChannel  
`int port-channel 1; int range f0/1-2; switchport mode trunk` ... nastaví režim trunk  
`int port-channel 1; int range f0/1-2; switchport nonegotiate` ... vypne vyjednávání o spojení a trunku  
`int port-channel 1; int range f0/1-2; channel-group 1 mode desirable`  
`do sh int fa0/1 etherchannel` ... ukáže nastavení EtherChannelu  

### VLAN – Virtual LAN

`vlan 2` ... nastaví VLAN 2  
`vlan 2; name Sales` ... pojmenuje VLAN 2  
`int f0/0; switchport access vlan 2` ... povolí přístup z f0/0 pouze do VLAN 2  
`int f0/1; switchport mode trunk` ... povolí trvalý režim trunk pro f0/1  
`int f0/1; switchport nonegotiate` ... nikdy nevyjednává; lze použít pro access nebo trunk port  
`int f0/1; switchport mode access` ... nastaví f0/1 jako non-trunk a přesvědčí partnery, aby byli také non-trunk  
`int f0/1; switchport mode dynamic auto` ... je non-trunk a když soused nabídne trunk, převede se na trunk  

`int f0/1; switchport mode dynamic desirable` ... je non-trunk, ale přesvědčuje ostatní, aby se společně převedli na trunk  
`int f0/1; switchport trunk allowed` ... povolí režim trunk – přenos informací VLAN  
`int f0/1; switchport trunk pruning vlan 3-4` ... povolí režim trunk pouze pro vybrané VLAN  
`int f0/1; switchport trunk encapsulation dot1q` ... přepne režim trunk na 802.1Q  
`int f0/1; switchport trunk encapsulation isl` ... přepne režim trunk na ISL  
`int f0/1; switchport trunk allowed vlan add 2-5` ... přidá do povolených VLAN 2–5  
`int f0/1; switchport trunk allowed vlan all` ... přidá do povolených VLAN všechny VLAN  
`int f0/1; switchport trunk allowed vlan none` ... zruší povolené VLAN  
`int f0/1; switchport trunk allowed vlan remove 2-5` ... odebere z povolených VLAN 2–5  

`int f0/1; switchport trunk native vlan 40` ... změní nativní VLAN z 1 na 40  
`int f0/1; no switchport trunk native vlan` ... zruší nativní VLAN a nyní bude VLAN 1  
`vtp mode server` ... nastaví VTP (VLAN Trunk Protocol) na switchi jako server  
`vtp mode client` ... nastaví VTP jako klienta  
`vtp domain AAA` ... nastaví jméno domény  
`vtp password HESLO` ... nastaví heslo  
`do show vlan`  
`do show vtp password` ... ukáže heslo  
`do show vtp status` ... ukáže nastavení VTP  

`do sh int trunk`  

### Firewall switche

`mac access-list extended RULE2` ... vytvoří RULE2  
`mac access-list extended RULE2; deny any host 000d.29bd.4b85` ... zakáže tok na definovanou MAC adresu  
`mac access-list extended RULE2; permit any any` ... povolí vše ostatní  
`do show access-list` ... ukáže seznamy přístupů  

`do show access-group`  
`int f0/6; mac access-group RULE2 in` ... aplikuje RULE2 na f0/6  

## IP verze 6

`int f0/1; ipv6 enable` ... zapne IPv6 pro f0/1  
`ipv6 dhcp pool test` ... definuje server DHCP  

`ipv6 dhcp pool test; domain-name priklad.cz` ... definuje jméno domény  
`ipv6 dhcp pool test; prefix-delegation pool test lifetime 3600 3600` ... nastaví dobu platnosti  
`int fa 0/0; ipv6 dhcp server test` ... aktivuje definovaný server DHCP  
`ipv6 router rip 1` ... aktivuje RIPng, proces 1  
`int f 0/0; ipv6 rip 1 enable` ... nastaví RIPng pro FastEthernet 0/0  
`ipv6 router eigrp 10` ... aktivuje EIGRPv6 AS=10 (autonómní systém)  
`ipv6 router eigrp 10; no shutdown` ... spustí EIGRPv6  
`int f 1/0; ipv6 eigrp 10` ... aktivuje EIGRPv6 pro AS 10  
`ipv6 router ospf 10` ... aktivuje OSPFv3, proces číslo 10  

`ipv6 router ospf 10; router-id 1.1.1.1` ... nastaví číslo routeru OSPFv3  
`int f 1/1; ipv6 ospf 10 area 0.0.0.0` ... aktivuje OSPFv3 v oblasti 0 pro zařízení f 1/1  
`ipv6 unicast-routing` ... povolí předávání IPv6  
`int f 0/0; ipv6 address 2001:bd8:3c4d:1::/64 eui-64` ... nastaví IPv6 adresu, zbytek doplní automaticky podle MAC adresy f0/0  
`int tunnel 0` ... vytvoří tunel  
`int tunnel 0; ipv6 address 2001:bd8:1:1::/64` ... přiřadí IPv6 adresu tunelu  
`int tunnel 0; tunnel source 192.168.30.1` ... přiřadí IP adresu tunelu  
`int tunnel 0; tunnel destination 192.168.30.2` ... nastaví cíl tunelu  
`int tunnel 0; tunnel mode ipv6ip` ... nastaví typ tunelu IPv6-over-IPv4  
`do sh ipv6 protocols`  

`do sh ipv6 rip`  
`do sh ipv6 route`  
`do sh ipv6 ospf neighbor`  
`do debug ipv6 rip`  
`do debug ipv6 ospf packet`  
`un all` ... vypne režim debug  
`do debug ospf hello`
