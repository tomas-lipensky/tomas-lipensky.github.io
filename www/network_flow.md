---
title: network_flow
---

## Inspekce síťového toku

`mitmproxy` ... [Man in the middle proxy](https://www.owasp.org/index.php/Man-in-the-middle_attack) pro sledování provozu na weby (http a ssl proxy), malý [howto](https://blog.heckel.xyz/2013/07/01/how-to-use-mitmproxy-to-read-and-modify-https-traffic-of-your-phone/) a nebo [toto](https://www.trustwave.com/Resources/SpiderLabs-Blog/Intercepting-SSL-And-HTTPS-Traffic-With-mitmproxy-and-SSLsplit/). Návod na instalaci viz [python](../dev/python.html) stránka. Různé druhy [proxy módů.](http://docs.mitmproxy.org/en/stable/modes.html)  
[DoubleCloud Proxy](https://www.doublecloud.org/doublecloud-proxy/) ... jednoduchá Java reverse proxy, kterou lze použít např. na debugging API za HTTPS  
OWASP ZAP ... MITM & penetration test tool  
SSLSplit ... MITM pro obecné SSL protokoly, ne jen na HTTPS  
`firebug` ... doplněk pro Firefox pro zobrazování http/https dotazů a odpovědí  

`tcpdump -tn` ... ukazuje TCP pakety, adresy ukazuje jako IP adresy  
`tcpdump -c 20 -s 0 -i any -A 'host 9.220.24.160 and tcp port http'` ... ukáže, jaké balíčky a jejich obsah šly na adresu/port  
`tcpdump -vv -x -X -s 1500 -i eth1 'port 25'` ... vypíše obsah paketů, co chodí na SMTP (pošta), viz [tcpdump](https://danielmiessler.com/study/tcpdump/)  
`tcpdump -n -c 30000 -w /root/port.80.debug.txt` ... uložení provozu do souboru (30 000 paketů)  
`tcpdump -X -vv -r /root/port.80.debug.txt` ... analýza provozu ze souboru

## Přeposílání, směrování, překonávání uzavřených sítí

[`tinyproxy`](https://www.rosehosting.com/blog/install-and-configure-tinyproxy/) ... HTTP a HTTPS proxy  
`ssh -R 8888:localhost:8888 user@server` ... forwardování proxy  
`export http_proxy="http://localhost:8888"` ... nastavení HTTP proxy na Linuxu  
`export https_proxy="https://localhost:8888"` ... nastavení HTTPS proxy na Linuxu

## Firewall a změny síťového toku - network rules

[iptables](../os/lin-net.html)
