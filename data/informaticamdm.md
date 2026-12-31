---
title: Informatica MDM
---

ORS - metadata pro Informatica MDM

## Externí odkazy

[community.informatica.com](https://community.informatica.com/message/111559)  
[Install guide](http://www.scribd.com/doc/239239225/MDM-901-Install-Guide#scribd)  
[Informatica for beginners](http://www.deepinopensource.com/informatica-tutorials-beginners/)  

## Interní odkazy

[WAS](../www/was.html)  

## URL aplikace

`http://IP:7507/` ... MDM aplikace  
`https://IP:9043/ibm/console/` ... WAS administrační konzole  

## Procesy, adresáře, konfigurační soubory

## Start/stop

## Příkazy

`export SIP_HOME=/opt/applications/websphere/MDM/hub/server` ... definice domovského adresáře pro HUB Server  
`export SIP_HOME=/opt/applications/websphere/MDM/hub/cleanse` ... definice domovského adresáře pro Cleanse  
`export JAVA=/usr/WebSphere/v7.0/AppServer/java/jre/bin/java` ... definice Javy  
`. $SIP_HOME/setSiperianEnv.sh` ... nastaví MDM proměnné prostředí  
`$JAVA  -classpath $SIP_HOME/lib/ProductVersion.jar:$SIP_HOME/lib/xml-apis.jar:$SIP_HOME/lib/log4j-1.2.16.jar:$SIP_HOME/lib/xercesImpl.jar com.siperian.ia.prodversion.SoftwareVersionInfo $SIP_HOME` ... verze MDM  
`$JAVA  -classpath $SIP_HOME/lib/siperian-common.jar com.siperian.common.security.Blowfish PASSWORD_KEY "PASSWORD"` ... zakryptuje heslo  

## Instalace

`$SIP_HOME/postInstallSetup.sh -Ddatabase.password=$DB_PASSWORD-CMX -Dwebsphere.password=$WAS_PASSWORD` ... nainstaluje MDM do aplikačního serveru (WAS)  
`$SIP_HOME/patchInstallSetup.sh` ... aplikuje záplaty  

### Resource kit

`../hub/resourcekid/automation/*Tools*/MDMResourceKit_BATCH/scripts/get_encr_pwd.cmd` ... zakryptuje heslo  
