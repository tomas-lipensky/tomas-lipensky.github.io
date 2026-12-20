---
title: WebSphere Portal
---

## Externí Odkazy

[IBM Support Assistant Lite](https://www-304.ibm.com/support/docview.wss?rs=688&uid=swg24008662) w WebSphere Portal  

## wpscript

`wp_root/bin/wpscript.sh -port 8882` ... interaktivní mód  
`wp_root/bin/wpscript.sh -port 8882 -conntype SOAP` ... interaktivní mód, typ spojení SOAP (RMI, NONE)  
`wp_root/bin/wpscript.sh -port 8882 -f script.jacl portaladmin adminpwd` ... spuštění JACL scriptu pod uživatelem portaladmin  
`wp_root/bin/wpscript.sh -port 8882 -profile loginprofile.jacl -f script.jacl` ... spuštění JACL scriptu pod uživatelským profilem  
`wp_root/bin/xmlaccess.sh -in control.xml -user user -pwd pwd -url Myhost:9081/wps/config -out result.xml` ... poslání XML příkazu v control.xml  
`wp_root/bin/xmlaccess.sh -in wp_root/config/work/setup_Portal.xml -user user -pwd pwd -url PortalConfigURL -out result.xml` ... obnovení Portálu  

Interaktivní mód:  

wp_root/bin/wpscript.sh -port 8882  
wsadmin&gt; $Portal login wpsadmin pwsadmin  
wsadmin&gt; $Content find page uniquename "wps.My Portal.Welcome" select  
wsadmin&gt; $Content create page "My New Page" html

Příkazy:

$Portal help  
$Portal login USER PASSWD  
$Portal logout  
$Content help  
$Content select the root ... ukáže ID root dokumentu  
$Content select [$Content create label AAA] ... ukáže ID vytvořeného labelu AAA  
$Content create page BBB ... Vytvoří stránku BBB  
$Layout help  
$Layout help select  
$Portlet – MBeam Portlet  
$Look – MBeam Look  
$Access  
$Paclist  

## xmlaccess

Export celého portálu:  
&lt;?xml version="1.0" encoding="UTF-8"?&gt;  
&lt;request type="update" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="PortalConfig_1.3.xsd" **type="export"** export-users="false"&gt;  
&lt;portal action="export"/&gt;  
&lt;/request&gt;

Získání seznamu všech zdrojů stejného typu:  
&lt;?xml version="1.0" encoding="UTF-8"?&gt;  
&lt;request type="update" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="PortalConfig_1.3.xsd" **type="export"** create-oids="false"&gt;  
&lt;portal action="locate"&gt;  
&lt;content-node action="export" objectid="*"/&gt;  
&lt;/portal&gt;  
&lt;/request&gt;

Získání konkrétní stránky z portálu pomocí unikátního jména:  
&lt;?xml version="1.0" encoding="UTF-8"?&gt;  
&lt;request type="update" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="PortalConfig_1.3.xsd" **type="export"**&gt;  
&lt;portal action="locate"&gt;  
&lt;content-node action="export" uniquename="wps.MyPortal.Welcome.My Page"/&gt;  
&lt;/portal&gt;  
&lt;/request&gt;

Získání stránky se všemi potomkovými objekty:  
&lt;?xml version="1.0" encoding="UTF-8"?&gt;  
&lt;request type="update" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="PortalConfig_1.3.xsd" **type="export"** create-oids="true"&gt;  
&lt;portal action="locate"&gt;  
&lt;content-node action="export" objectid="wps.My Portal" export-descendents="true"/&gt;  
&lt;/portal&gt;  
&lt;/request&gt;

Modifikace Unikátního jména:  
&lt;?xml version="1.0" encoding="UTF-8"?&gt;  
&lt;request type="update" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="PortalConfig_1.3.xsd" **type="update"** create-oids="false"&gt;  
&lt;portal action="locate"&gt;  
&lt;content-node action="update" objectid="_6_003II98OB041FAI_255" uniquename="my.portal.news"/&gt;  
&lt;/portal&gt;  
&lt;/request&gt;
