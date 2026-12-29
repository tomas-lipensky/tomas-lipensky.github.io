---
title: WEB - http
---

Sítový protokol který slouží hlavně na přenos HTML stránek. Pracuje na TCP protokolu, je typu state-less, naváže spojení, získá co chce a ukončí spojení. HTTP protokol se připojuje k webovým (http) serverům, jako třeba [Apache](/linux/services.html#httpd).
HTTP odděluje požadavek (request) od odpovědi (reply) prázdným řádkem.

[HTTP na cs.wikipedia.org](http://cs.wikipedia.org/wiki/Hypertext_Transfer_Protocol)  
[HTTP na en.wikipedia.org](http://en.wikipedia.org/wiki/Http)  
[parametry HTTP hlavičky](http://en.wikipedia.org/wiki/List_of_HTTP_headers)  
[status kódy HTTP](http://en.wikipedia.org/wiki/List_of_HTTP_status_codes)  

==Otestování http služby, primitivní získání dat z http serveru (http 1.0):==

```bash
telnet tomas.lipensky.cz 80
GET /
```

==Otestování http služby, http/1.1 minimální získání dat z http serveru:==

```bash
telnet tomas.lipensky.cz 80
GET / HTTP/1.1
Host: tomas.lipensky.cz
```

## Otestování http služby, http/1.1 minimální získání dat z http serveru

```bash
telnet tomas.lipensky.cz 80
GET / HTTP/1.1
Host: tomas.lipensky.cz
```

==Otestování http služby přes http proxy==

```bash
telnet proxy.server.com 8080
CONNECT google.com:80 HTTP/1.0
```

## Otestování http služby, http/1.1 minimální získání dat z http serveru

```bash
telnet tomas.lipensky.cz 80
POST / HTTP/1.1
Host: tomas.lipensky.cz
User-Agent: Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1)
Accept: text/xml,application/xml,application/xhtml+xml,text/html;q=0.9,text/plain;q=0.8video/x-mng,image/jpeg,image/gif;q=0.2,*/*;q=0.1
Accept-Language: en-us,en;q=0.5
Accept-Encoding: gzip,deflate
Accept-Charset: ISO-8859-1,utf-8;q=0.7,*;q=0.7
Keep-Aplive: 300
Connection: keep-alive

Color=dark&taste=bitter
```

## HTTP Proxy

```bash
telnet 1.2.3.4 8080
CONNECT 1.2.3.5:80 GET /
```

## Další příkazy pro http komunikaci

wget, curl, GET ... viz [Unix - příkazy](/unix/commands.html)
