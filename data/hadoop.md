---
title: Apache Hadoop
---

## Architektura

- Node - jednotlivý počítač
- Rack - 30-40 Nodů na stejném switchi - velký síťový provoz
- Cluster - Racky spravované pomocí Hadoop

## Komponenty

- Distribuované filesystémy: Hadoop Distributed File System (HDFS), nebo IBM Spectrum Scale
- MapReduce Engine - Framework na provádění kalkulací na datech v FS a obsahující časovač a resource manager

## Projekty související s Hadoop

- Lucene je knihovna na engine textového vyhledávání napsaná v Java
- Hbase je Hadoop databáze
- Hive poskytuje data warehousing nástroj k extrakci, transformaci a natažení (ETL) dat, a dotazování těchto dat uložených v Hadoop souborech
- Pig je high level jazyk, který produkuje MapReduce kód k analýze velkých množin dat
- Spark je cluster computing framework
- ZooKeeper je centralizovaná konfigurační služba a jmenný registr pro velké distribuované systémy
- Ambari spravuje a monitoruje Hadoop clustery pomocí intuitivního web UI
- Avro je data serialization system
- UIMA je architektura pro vývoj, nalézání, kompozici a nasazování pro analýzu nestrukturovaných dat
- Yarn is a large-scale operating system for big data applications
- Mapreduce is a software framework for easily writing applications which processes vast amounts of data
- Highly extensible, highly scalable Web crawler Nutch 1.x enables fine grained configuration, relying on Apache Hadoop™ data structures, which are great for batch processing.
- Jaql is primarily a query language for JavaScript Object Notation (JSON)
- [IBM BigInsight Quick Start Edition](https://ibm-open-platform.ibm.com/biginsights/download-pages/download-qse-vm/?&S_TACT=M1610EPW)

### HDFS

FS na existujících FS operačního systému, navržený k toleranci selhání komponent a k obsahování velkých souborů. Malé soubory - pomalý přístup. Hledání drahá operace. Designováno na streamy nebo sekvenční data. Hadoop blok je soubor na disku o jisté velikosti (například 128MB).
