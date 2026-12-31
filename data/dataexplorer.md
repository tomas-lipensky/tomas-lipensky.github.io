---
title: Watson Explorer
---

Původně Data Explorer od [Vivisimo](http://en.wikipedia.org/wiki/Vivisimo), později Vivisimo převzala IBM a přejmenovala na IBM Infosphere Data Explorer, nyní IBM Watson Explorer. Data Explorer umí procházet informační zdroje, ať již uvnitř podniku či na internetu či u obchodních partnerů, indexovat a kolektovat informace a nabízet jejich souhrn a vyhledávání. Komponenty WEX jsou [Zookeeper](https://zookeeper.apache.org/) (centrální správce konfigurací a synchronizaci služeb, podporující clustery) a [Velocity](http://velocity.apache.org/engine/1.7/overview.html) (template engine - MVC přístup) od Apache.

## Externí odkazy

[Pěkný popis WEX na DW](https://www.ibm.com/developerworks/community/blogs/IMRedbooks/entry/a_quick_view_of_ibm_infosphere_data_explore?lang=en)  
[Knowledge Center](http://www.ibm.com/support/knowledgecenter/en/SS8NLW_11.0.0/watsonexplorer_11.0.0.html)  

## Procesy, adresáře, konfigurační soubory

`org.apache.zookeeper.server.quorum.QuorumPeerMain` ... [Zookeeper](https://zookeeper.apache.org/)  
`/opt/IBM/IDE/AppBuilder/wlp/bin/tools/ws-server.jar AppBuilder` ... AppBuilder  
`org.eclipse.help.base.infocenterApplication` ... InfoCenter  
`/opt/IBM/IDE/ResultsModule/wlp/lib/ws-launch.jar ResultsModule` ... results module  
`/opt/ibm/IDE/Engine/bin/indexer-service`  
`/opt/ibm/IDE/Engine/bin/collection-service`  
`/opt/ibm/IDE/Engine//bin/collection-service-dispatch`  
`/opt/ibm/IDE/Engine/bin/query-service`  
`/opt/ibm/IDE/Engine/webserver/httpd` ... Apache Http Server  

## Start/stop/status/info

**Start**
`nohup /opt/ibm/IDE/InfoCenter/IC_start.sh &` ... spustí Data Explorer InfoCenter  
`/opt/IBM/IDE/Engine/bin/velocity-startup --yes --start-query-service` ... spustí Data Explorer Engine včetně WebServeru  
`nohup /opt/IBM/IDE/ResultsModule/wlp/bin/server start ResultsModule &` ... spustí Data Explorer Results Module  
`/opt/IBM/IDE/ZooKeeper/zookeeper/bin/zkServer.sh start` ... nastartuje ZooKeeper  
`nohup /opt/IBM/IDE/AppBuilder/wlp/bin/server start AppBuilder &` ... nastartuje AppBuilder  

**Stop**
`/opt/IBM/IDE/Engine/bin/velocity-shutdown --yes` ... zastaví Data Explorer Engine včetně Web Serveru  
`/opt/IBM/IDE/ResultsModule/wlp/bin/server stop ResultsModule` ... zastaví Data Explorer Results Module  
`/opt/IBM/IDE/AppBuilder/wlp/bin/server stop AppBuilder` ... zastaví AppBuilder  
`/opt/IBM/IDE/ZooKeeper/zookeeper/bin/zkServer.sh stop` ... zastaví ZooKeeper  
`/opt/ibm/IDE/InfoCenter/IC_end.sh` ... zastaví Data Explorer InfoCenter  
`/mnt/DataExplorer/IDE/Engine/bin/velocity-webserver stop` ... stop jen Web Serveru  

**Status**
`/mnt/DataExplorer/IDE/Engine/bin/velocity-webserver info` ... status Web Serveru  
`velocity-cmd ping` ... zkusí ping Explorera  
`Engine/bin/velocity-status` ... status Data Explorera, výpis procesů  

## Služby

`http://localhost:9080/vivisimo/cgi-bin/admin`  
`http://localhost:9081/ResultsModule`  
`http://localhost:9082/AppBuilder`
