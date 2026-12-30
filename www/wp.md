---
title: WebSphere Portal
---

## Externí odkazy

[IBM Support Assistant Lite](https://www-304.ibm.com/support/docview.wss?rs=688&uid=swg24008662) pro WebSphere Portal  

## wpscript

`wp_root/bin/wpscript.sh -port 8882` ... interaktivní mód  
`wp_root/bin/wpscript.sh -port 8882 -conntype SOAP` ... interaktivní mód, typ spojení SOAP (RMI, NONE)  
`wp_root/bin/wpscript.sh -port 8882 -f script.jacl portaladmin adminpwd` ... spuštění JACL scriptu pod uživatelem portaladmin  
`wp_root/bin/wpscript.sh -port 8882 -profile loginprofile.jacl -f script.jacl` ... spuštění JACL scriptu pod uživatelským profilem  
`wp_root/bin/xmlaccess.sh -in control.xml -user user -pwd pwd -url Myhost:9081/wps/config -out result.xml` ... poslání XML příkazu v control.xml  
`wp_root/bin/xmlaccess.sh -in wp_root/config/work/setup_Portal.xml -user user -pwd pwd -url PortalConfigURL -out result.xml` ... obnovení Portálu  

Interaktivní mód:  

`wp_root/bin/wpscript.sh -port 8882`  
`wsadmin> $Portal login wpsadmin pwsadmin`  
`wsadmin> $Content find page uniquename "wps.My Portal.Welcome" select`  
`wsadmin> $Content create page "My New Page" html`

Příkazy:

`$Portal help`  
`$Portal login USER PASSWD`  
`$Portal logout`  
`$Content help`  
`$Content select the root` ... ukáže ID root dokumentu  
`$Content select [$Content create label AAA]` ... ukáže ID vytvořeného labelu AAA  
`$Content create page BBB` ... vytvoří stránku BBB  
`$Layout help`  
`$Layout help select`  
`$Portlet` – MBean Portlet  
`$Look` – MBean Look  
`$Access`  
`$Paclist`  

## xmlaccess

Export celého portálu:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<request xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="PortalConfig_1.3.xsd" type="export" export-users="false">
<portal action="export"/>
</request>
```

Získání seznamu všech zdrojů stejného typu:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<request xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="PortalConfig_1.3.xsd" type="export" create-oids="false">
<portal action="locate">
<content-node action="export" objectid="*"/>
</portal>
</request>
```

Získání konkrétní stránky z portálu pomocí unikátního jména:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<request xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="PortalConfig_1.3.xsd" type="export">
<portal action="locate">
<content-node action="export" uniquename="wps.MyPortal.Welcome.My Page"/>
</portal>
</request>
```

Získání stránky se všemi potomkovými objekty:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<request xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="PortalConfig_1.3.xsd" type="export" create-oids="true">
<portal action="locate">
<content-node action="export" objectid="wps.My Portal" export-descendents="true"/>
</portal>
</request>
```

Modifikace unikátního jména:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<request xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="PortalConfig_1.3.xsd" type="update" create-oids="false">
<portal action="locate">
<content-node action="update" objectid="_6_003II98OB041FAI_255" uniquename="my.portal.news"/>
</portal>
</request>
```
