---
title: Edge
---

`dscontrol highavailability status` ... status load balanceru  
`dscontrol highavailability takeover` ... přepnutí služby load balanceru na druhý node (active → passive, passive → active)  
`dscontrol manager status` ... status Edge managera  
`ps -ef | grep com.ibm.internet.nd.server.SRV_KNDConfigServer` ... tento proces má jet na active node load balanceru  
`dscontrol manager report` ... report load balancování – které destinace jsou aktivní atd.  
`dscontrol executor report` ... statistiky load balancování  
`dscontrol cluster status b2c-2010` ... status jednotlivého clusteru  
`dscontrol logstatus` ... info o logu  
`dscontrol manager status` ... info o logu managera  
`dscontrol port status b2c-2010:443` ... status portu  
`dscontrol server status b2c-2010:443:cws08` ... status serveru  
`dscontrol server down b2c-2010+vip6:80+443:cws08` ... označí server, že je dole  
`dscontrol server up b2c-2010+vip6:80+443:cws08` ... označí server, že je zase v provozu  
`cd /opt/ibm/edge/lb/servers/configurations/dispatcher/; dscontrol file save configuration-au-aaaa-mm-jj` ... backup konfigurace (po přidání, vyjmutí serveru, clusteru nebo VIP se doporučuje restart)  
`/opt/ibm/edge/lb/servers/configurations/dispatcher/default.cfg` ... konfigurační soubor  
`dscontrol file newload default.cfg` ... načte změny v konfiguraci
