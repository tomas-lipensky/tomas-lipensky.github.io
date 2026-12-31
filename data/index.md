---
title: index
---

## Architektura

Obecně každá aplikace pro nakládání s daty (ETL - extract transform load, business intelligence, master data management, ...) se skládá z mnoha komponent, přičemž jedna z komponent je:

[aplikační server](../www/) a aplikace v něm, která zajišťuje webový management

a další komponenty, které provádějí přímo manipulaci s daty.

## Odkazy

[Big Data and Analytics University](http://learning2.atlanta.ibm.com/qpg/university.nsf/analytics/BDA-Lobby) na learning2.atlanta.ibm.com  
[IBM BigData & Analytics Hub](http://www.ibmbigdatahub.com/)  

## ETL nástroje (Extract Transform Load)

[Infosphere Datastage](datastage.html) (Infosphere Information Server)  
[Oracle Warehouse Builder](owb.html)  
[Oracle Data Integrator](odi.html)  
Informatica PowerCenter Express - <https://community.informatica.com/solutions/pcexpress>  
[Informatica PowerCenter](informatica.html) - <http://etl-tools.info/informatica/components.html> <http://etl-tools.info/informatica/tutorial.html>  
[Talend ETL](https://www.talend.com/products/talend-open-studio/) - OpenSource ETL

## Kontinuální přísun dat - zpracování

[IBM Streams](streams.html)  

## Business Intelligence

[IBM Cognos BI](cognos.html) - [Business Intelligence](http://en.wikipedia.org/wiki/Business_intelligence) - Reporty, analýzy, dashboardy a skórování z dat
[IBM Cognos TM1](tm1.html)
[IBM Cognos Insight](http://www.ibm.com/software/products/us/en/cogninsi) - Analýzy, vizualizace a sdílení dat
[IBM Cognos Express](http://www-01.ibm.com/software/analytics/cognos/express/)
IBM SPSS
[IBM SPSS Modeler](http://www-01.ibm.com/software/analytics/spss/products/modeler/) - prediktivní analýza
[IBM SPSS Data Collection](http://www-01.ibm.com/software/analytics/spss/products/data-collection/)
[IBM SPSS Statistics](http://www-01.ibm.com/software/analytics/spss/products/statistics/) - Statistiky na porozumění dat a trendů
[IBM SPSS Collaboration and Deployment Services](http://www.ibm.com/software/products/us/en/spss-collaboration) - automatizace analytického procesu a bezpečné sdílení
[IBM Predictive Maintenance and Quality](http://www.ibm.com/software/products/us/en/predictive-maintenance-quality)
[IBM Algorithmics software](http://www-01.ibm.com/software/uk/analytics/algorithmics/) - financial analytics tool for decisions based on risk management
[IBM OpenPages](http://www-01.ibm.com/software/uk/analytics/openpages/) - tool for risk and compliance management
[DB2 Query Management Facility](http://www-03.ibm.com/software/products/en/qmf)
Microstrategy
[Pentaho](pentaho.html)
[Oracle BI](obi.html)
[Oracle Business Intelligence Discoverer](obid.html) (Oracle Discoverer)
[Oracle Hyperion](hyperion.html) ... [Business Intelligence](http://en.wikipedia.org/wiki/Business_intelligence)- rozhodovací software a měření výkonu podniku

## Master data management

[InfoSphere MDM CS](mdm.html) - Master Data Management Collaboration Server (Collaboration Edition)
[WebSphere Product Center](http://www.ibm.com/developerworks/data/tutorials/dm0608lee/) nebo PIM
Physical MDM
[WebSphere Customer Center](http://www-01.ibm.com/software/data/masterdata/customer/)
[Informatica MDM](informaticamdm.html)

## Data Explorers

[IBM Watson Explorer](dataexplorer.html) - IBM InfoSphere Data Explorer ... Aplikace na procházení dat - objevuje, spojuje, nabízí a umožňuje prohledávání dat
[ELK (Elastic stack)](https://www.quora.com/What-is-the-ELK-stack) - Log management platforma - přijímání logů a eventů, hledání v logách, analýza logů (bezpečnost, performance, ...). Více na [qbox](https://qbox.io/blog/welcome-to-the-elk-stack-elasticsearch-logstash-kibana)
[Elasticsearch](https://en.wikipedia.org/wiki/Elasticsearch) ... vyhledávací engine postavený na [Apache Lucene](https://en.wikipedia.org/wiki/Apache_Lucene)
[Kibana](https://en.wikipedia.org/wiki/Kibana) ... vizualizační plugin do Elasticsearch
[Logstash](https://wikitech.wikimedia.org/wiki/Logstash) ... Nástroj na managování událostí a logů
[Apache Lucene](https://en.wikipedia.org/wiki/Apache_Lucene) ... java knihovna na získávání informací
[Apache Solr](https://en.wikipedia.org/wiki/Apache_Solr) ... Vyhledávací engine postavený na [Apache Lucene](https://en.wikipedia.org/wiki/Apache_Lucene)
[Apache Kafka](https://en.wikipedia.org/wiki/Apache_Kafka) ... stream processing platforma (streamy jako logy, audio, video, ...) - [pěkný tutoriál](https://www.tutorialspoint.com/apache_kafka/apache_kafka_integration_spark.htm)
[Apache Spark](https://en.wikipedia.org/wiki/Apache_Spark) ... cluster framework použitelný např. s Kafka. Komponenty - Spark SQL, Spark streaming, GraphX, MLlib Machine Learning

## Nástroje na řízení růstu dat

IBM InfoSphere Optim Grow ... Aplikace na správu politiky růstu dat - přesouvání dat na levnější média, zálohování, mazání atd.

## Nástroje na kryptování dat

[Infosphere Guardium Data Encryption - GDE](gde.html) ... Nástroj na enkrypci a zpřístupnění dat na základě politik

## Big Data

Netezza
[Teradata Warehouse](../db/teradata) - datový sklad pro strukturovaná data v řádu petabajtů
Hadoop ... clusterový filesystem - spojování datových úložišť na tisících nodů - datové úložiště na nestrukturovaná data
[PFA](http://dmg.org/pfa/docs/motivation/) ... Portable Format for Analytics ... metoda k využití hadoop a jiných nástrojů na analýzu dat
Aster DB - discovery platforma - řešení na polostrukturovaná data - ukládání, transformace nestrukturovaných na polostrukturovaná
Hortonworks - Nahrávání nestrukturovaných dat pomocí Aster do datového skladu
