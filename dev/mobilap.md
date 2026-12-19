---
title: Mobilní aplikace
---

## Externí odkazy

[Linuxjournal.com - Developing Portable Mobile Web Applications](http://www.linuxjournal.com/article/10789?page=0,1), [Zdrojový kód](ftp://ftp.linuxjournal.com/pub/lj/listings/issue197/10789.tgz)  

## Jednoduché webové aplikace z Linuxjournalu, viz Externí odkazy

Napsání přenosné javové aplikace mezi systémy (iPhone, iTab, Android) není snadné. Pro každý typ přenosného zařízení se aplikace musí vyvíjet pod svým vlastním vývojovým prostředím - SDK.
Lze však vytvořit mobilní aplikace jako HTML stránky + Javaskriptový ovládací prvek (MVC - Model View Controler koncept), jelikož HTML5 již podporuje mnoho funkcí, jako třeba zápis dat,
geolokace, stav baterie atd. Jednotlivé mobilní zařízení používají různý engine ve webovém prohlížeči, ale oboje - iPhone/iTab a Android používají [WebKit](http://iwebkit.net) (i když různých verzí). Jednotný vzhled zajistí
knihovna [jQTouch](http://www.jqtouch.com), zápis se provádí pomocí SQLite.  
Výsledná aplikace se buď zabalí SDKkem do formy aplikačního balíčku, nebo se z aplikace udělá tzv. HTML5 Offline Application a to tak, že se přidá do značky &lt;html&gt; atribut **manifest="webnotes.manifest"**.
Pokud se umístí aplikace na Web, pak se do nastavení Apache Httpd serveru přidá **AddType text/cache-manifest .manifest**.

[index.html](mobilap1/index.html)  
[javascript/webnotes.js](mobilap1/webnotes.js)
