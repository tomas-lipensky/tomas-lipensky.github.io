---
title: JBoss Application Server
---

[JBoss - Getting Started Guide](http://docs.redhat.com/docs/en-US/JBoss_Enterprise_Application_Platform/4.3/pdf/Getting_Started_Guide/JBoss_Enterprise_Application_Platform-4.3-Getting_Started_Guide-en-US.pdf)  
[Dokumentace k JBoss](http://www.jboss.org/jbossas/docs)  
[http://localhost:8080/](http://localhost:8080/)  

## Aplikace pro JBoss

např. [FAS](http://www.cse.chalmers.se/research/hats/node/150) (Fredhopper Access Server)  

## Start/stop

`echo $JAVA_HOME` ... ověření cesty k Java JDK  
`echo $JBOSS_HOME` ... ověření cesty k JBoss  
`bin/run.sh` ... spuštění JBoss  
`bin/run.sh -c minimal` ... spustí JBoss s profilem "minimal"  
`bin/shutdown -S` ... ukončení JBoss  
`bin/standalone.sh -b 1.2.3.4 -bmanagement 1.2.3.4` ... spustí JBoss ve standalone módu, aplikace na IP 1.2.3.4, admin konzole na 1.2.3.4  
`./standalone.sh server-config=standalone-full-ha.xml -b 1.2.3.4 -bmanagement 1.2.3.4` ... použije profil full-ha  

## Profily

`ls server/*` ... seznam profilů  
`server/default/conf/jboss-service.xml` ... základní služby profilu  

## Konfigurace

`mgmt-users.properties` ... definice uživatelů do admin konzoly, lze přidat pomocí `add-user.sh`  
`bin/add-user.sh` ... přidá uživatele na management, či do aplikace  

## JBoss CLI

`bin/jboss-cli.sh --connect controller=1.2.3.4:9999` ... připojí CLI k domain controlleru 1.2.3.4:9999  
`help` ... help  
`ls` ... info  
`shutdown --host hostone` ... zastaví hosta  

## Služby

## twiddle

twiddle je nástroj na získání a pracování s MBeans z JBoss instance.

`twiddle -s /*server name*/ [command] mbean attribute` ... Usage of twiddle.sh  
`twiddle.sh -s bv_frameworkx serverinfo -cld` ... Getting a list of active mbeans is via command serverinfo. It has three options: c for count of mbeans, l to list them all and d for server domain name  
`twiddle.sh -s bv_frameworkx get [mbean] [attribute(s)]` ... Command get is to get values of attributes of mbeans. Attributes are optional, if you don't specify them all attributes will be written out. But some mbeans need to have the attributes specified. If you don't know the attributes name, you use...  
`twiddle.sh -s bv_frameworkx info [mbean]` ... Command get is to get values of attributes of mbeans. It will list all available information about mbean.  
`twiddle.sh -s localhost:44509 query 'jboss.system:*'`  
`twiddle.sh -s localhost:44509 get jboss.system:type=ServerInfo`  
`twiddle.sh -s localhost:44509 get jboss.system:type=ServerConfig`  
`twiddle.sh -s localhost:44509 query "jboss.jca:service=DataSourceBinding,*"`  
`twiddle.sh -s localhost:44509 query 'jboss.jdbc:*'`  
`twiddle.sh -s localhost:44509 query 'jboss.jca:*'`  

`query '*:*'`  
`query 'jboss.j2ee:*'`  
`query 'jboss:service=invoker,*'`  
`get jboss:service=invoker,type=jrmp RMIObjectPort StateString`  
`get jboss:service=invoker,type=jrmp`  
`get jboss.system:type=ServerInfo` ... Getting Server Information. Attributes: Port RmiPort  
`get jboss:service=JNDIView` ... Getting Global JNDI Information:  
`get jboss.system:type=Log4jService,service=Logging` ... Getting JBoss Logging Information  
`get jboss.system:service=ThreadPool` ... Getting Thread Pool information:  
`jboss:service=invoker,type=jrmp`  
`query "jboss.jca:service=DataSourceBinding,*"` ... Listing all datasources available  
`name=##,service=DataSourceBinding` ... To work with datasources use these mbeans, where ## is name of DS.  
`name=##,service=LocalTxCM`  
`name=##,service=ManagedConnectionFactory`  
`name=##,service=ManagedConnectionPool`  

### Důležité atributy

ConnectionCount shows how many connections are currently open to the database.  
AvailableConnectionCount shows how much room is left in the pool.  
ConnectionCreatedCount keep running totals of the number of connections created  
Connection-DestroyedCount keep running totals of the number of connections destroyed by the pool  
MinSize and MaxSize can be changed permanently in the xml configuration file.  

#### Logování : Log4j (Jakarta) - org.jboss.logging.Log4jService

`server/PROFIL/conf/jboss-log4j.xml` ... nastavení logování  

#### Bezpečnost : JAAS – org.jboss.security.plugins.JaasSecurityManagerService

`server/PROFIL/deploy/SERVICE.war/WEB/jboss-web.xml` ... (security-domain)  
`server/PROFIL/deploy/SERVICE.war/WEB/web.xml` ... (security-constraint)  
`server/PROFIL/conf/login-config.xml` ... (application-policy)  

#### JNDI : JNDI - org.jnp.server.NamingBeanImpl, org.jboss.naming.NamingService, org.jboss.naming.NamingProviderURLWriter, org.jboss.naming.JNDIView

#### JDBC

[Oracle 10 JDBC](http://www.oracle.com/technetwork/database/enterprise-edition/jdbc-10201-088211.html) ovladace  
Datasource settings are in files *-ds.xml. There are all necessary settings.  

### jms

<http://docs.redhat.com/docs/en-US/JBoss_Enterprise_SOA_Platform/5/html/ESB_Administration_Guide/chap-configuration.html#active_mq>

## Aplikace

### Tomcat

`/server/PROFIL/deploy/jbossweb.sar/server.xml`  

#### [Duke's Bank](http://download.oracle.com/javaee/5/tutorial/doc/gexaj.html)

#### [First Cup](http://download.oracle.com/javaee/6/firstcup/doc/gcqzl.html)

#### Java2EE příklady

## Produkty JBoss

JBoss Enterprise Application Platform (JBoss EAP) ... JBoss Application Server + Hibernate + JBoss Seam + JBoss Web Framework Kit  
JBoss Enterprise Web Platform (or JBoss EWP) ... JBoss Enterprise Application Platform s odstraněným profilem JBoss Aplikačního serveru  
JBoss Enterprise Portal Platform (or JBoss EPP) ... JBoss Enterprise Application Platform + GateIn + JBoss Portlet Bridge + Site Publisher  
JBoss Enterprise Web Server (or JBoss EWS) ... Tomcat + Apache – balíček pro rozsáhlé weby s lehkými aplikacemi  
JBoss Enterprise SOA Platform (or JBoss SOA Platform) ... JBossESB + Business rules engine + JBoss jBPM + JBoss EAP + JBoss Messaging + JBoss jBPM + JBoss SSO  
JBoss Enterprise Service Bus (or JBossESB, or JBoss ESB)  
[JBoss Operations Network](https://access.redhat.com/documentation/en-US/JBoss_Operations_Network/3.1/pdf/Admin_Setting_up_Monitoring_Alerts_and_Operations/JBoss_Operations_Network-3.1-Admin_Setting_up_Monitoring_Alerts_and_Operations-en-US.pdf) (or JBoss ON or JON) ... Nástroj na monitorování a řízení životního cyklu aplikací pro Enterprise Platformy (deploy na test, uat, prod) ([malá prezentace](http://www.jboss.org/dms/judcon/2012india/presentations/day1track1session6.pdf))  
JBoss Cache (or JBC)  
JBoss Netty - programátorské nástroje pro práci s I/O pro vytváření protokolů atd.  
JBoss Seam ... programátorské nástroje na tvorbu webových aplikací  
jBPM (Drools Workflow) ... Workflow engine k provádění business procesů  
JBoss Enterprise BRMS ... JBoss Rules + JBoss EWP + JBoss EAP  
Hibernate ... Nástroje na mapování objektů na data v db  
JBoss Rules (dříve Drools) ... Business Rule Management System (BRMS) nástroj  
GateIn Portal ... JBoss Portal + eXo Portal  
JBoss Developer Studio (JBDS) ... vývojové prostředí postavené na Eclipse s nástroji JBoss Tools  
JBoss Federated Single Sign-On (JBoss SSO) ... Součást JBoss SOA Platform na jedno přihlášení do federovaného systému  

## Ostatní produkty

[RootCause Transaction Instrumentation](http://www.rtiperformance.com/what-is-rti) (RTI) je rozšíření JON o performance aplikací (response time, reporting, analýzy)  

## Výkon

[Tipy na laďění výkonu](http://www.agileload.com/agileload/blog/2013/01/31/jboss-enterprise-application-platform-performance-tuning)
