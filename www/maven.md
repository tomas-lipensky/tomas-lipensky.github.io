---
title: Java aplikace - Maven
---

Apache Maven - nástroj na správu projektu. Umožňuje vést projekt od definice projektu, kompilaci zdrojových kódů v Javě, testování kódu, vytváření dokumentace, vytváření internetových stránek a distribuci balíčků.

## Externí odkazy

[maven.apache.org](http://maven.apache.org/)  

## Založení projektu a úvod od aplikace Maven

`maven -b -p POM.xml -d ~/maven -o AKCE1 AKCE2` ... spustí akce AKCE1 a AKCE2, nezobrazí logo (-b), zpracuje projekt POM.xml v adresáři ~/maven, bude pracovat v offline módu (-o)  
`maven -b genapp` ... (maven-genapp-plugin) vytvoří nový projekt – vytvoří project.xml a prvotní adresářovou strukturu  
`project.xml` ... definice obecných vlastností projektu  

## Práce s projektem

`maven -b pom:contentvalidate` ... (maven-pom-plugin) zkontroluje platnost POMu v projekt.xml  
`maven -b pom:validate` ... (maven-pom-plugin) zkontroluje posloupnost XML značek, nepovinné, ale zlepší přehlednost POMu  
`maven -b pom:deploy` ... zazálohuje POM do centrální databáze, ve jménu bude verze  
`maven -b pom:deploy-snapshot` ... zazálohuje POM do centrální databáze, ve jménu bude datum  
`maven -b pom:install` ... zazálohuje POM do lokální databáze, ve jménu bude verze  
`maven -b pom:install-snapshot` ... zazálohuje POM do lokální databáze, ve jménu bude datum  
`maven -b java:preparefilesystem` ... (maven-java-plugin) Připraví adresářovou strukturu pro kompilaci - tato procedura je obsažena i v java:compile  
`maven -b java:compile` ... provede přeložení kódu  
`maven -b java:jar-resources` ... zkopíruje závislosti do adresáře s přeloženým kódem  
`maven -b pmd:report` ... provede otestování zdrojových kódů programem pmd pravidly v souboru určeným vlastností maven.pom.rulesetfiles  
`maven -b pmd:cpd-report` ... vyhledává stejné zdrojové kódy  
`maven -b test:compile` ... (maven-test-plugin) provede překlad testovacích modulů  
`maven -Dtestmatch=\*kus_nazvu\* test:match` ... spustí jen testy s konkrétním kusem názvu  
`maven -b test:prepare-filesystem` ... připraví adresářovou strukturu pro testy  
`maven -Dtestcase=TEST1 test:single` ... provede pouze 1 test  
`maven -b test:test` ... provede všechny testy  
`maven -b test:test-resources` ... provede zkopírování závislostí potřebných pro testy  
`maven -b test:ui` ... spustí grafický interface pro testy  
`maven -b junit-report:report` ... provede konverzi výsledků testů do jednoho souboru junit-report.xml  
`maven -b jcoverage:on` ... spustí analýzu pokrytí zdrojového kódu testy  
`maven -b jcoverage:html-report` ... zkonvertuje zprávu z jcoverage:on do HTML  
`maven -b jar:jar` ... vytvoří archiv ze zkompilovaných souborů  
`maven -b jar:snapshot` ... provede snapshot archiv - archiv s časovým údajem v názvu  
`maven -b jar:deploy(-snapshot)` ... umístí archiv do centrálního úložiště  
`maven -b jar:install(-snapshot)` ... umístí archiv do lokálního úložiště  
`maven -b javadoc:generate` ... provede vygenerování dokumentace  
`maven -b javadoc:deploy(-snapshot)` ... provede nahrání dokumentace do centrálního úložiště  
`maven -b javadoc:install(-snapshot)` ... provede nahrání dokumentace do lokálního úložiště  
`maven -b xdoc:init` ... vytvoří adresářovou strukturu  
`maven -b xdoc:validate` ... zkontroluje vytvořené dokumenty xdoc (z javadoc)  
`maven -b xdoc:generate-from-pom` ... načte data z POMu  
`maven -b xdoc:transform` ... provede transformace dokumentace  
`maven -b site:generate` ... vygeneruje webové stránky projektu  
`maven -b site:run-reports` ... provede vybrané testy a zaktualizuje jejich výsledky na webových stránkách  
`maven -b site:ftpdeploy` ... nahrají se stránky přes FTP  
`maven -b site:sshdeploy` ... nahrají se stránky přes SSH  
`maven -b site:fsdeploy` ... nahrají se stránky v rámci FS  
`maven -b site:deploy` ... provede site:generate + nahrání stránek  
`maven -b dist:build` ... vytvoří archiv se zdrojovými kódy i s programem + s dokumentací pomocí maven-javadoc-pluginu  
`maven -b dist:build-bin` ... vytvoří archiv s programem a další s dokumentací  
`maven -b dist:build-src` ... vytvoří archiv se zdrojovými kódy  
`maven -b dist:build-setup` ... připraví adresářovou strukturu (danou vlastností maven.dist.dir)  
`maven -b dist:prepare-bin-filesystem` ... připraví adresáře pro archivy s programy  
`maven -b dist:prepare-src-filesystem` ... připraví adresáře pro archivy se zdroji  
`maven -b dist:deploy` ... provede přenos archivu na vzdálený server  
`maven -b dist:deploy-bin` ... přenese pouze archiv s binárkou  
`maven -b dist:deploy-snapshot` ... přenese pouze archiv s aktuálním obrazem stavu projektu  
`maven -b dist:deploy-src` ... přenese pouze archiv se zdroji  

## Vlastní cíle

Definují se pomocí souboru `maven.xml`
