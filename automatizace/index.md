---
title: Automatizace
---

## Architektura

Automatizační nástroje jsou aplikace, které slouží k automatické opakující se činnosti k ovládání jiných komponent. Obsahují většinou následující vrstvy:

- Prezentační - webový portál - aplikaci na aplikačním serveru která slouží k managování automatizace
- Vývojové prostředí (IDE) k definování automatizací
- Automatizační jádro (engine) vykonávající automatizaci

## DevOps

Development &amp; Operations - nástroje na pružný, rychlý a bezpečný vývoj a aplikaci na produkci.

[Objednání poskytování u IBM:](http://w3.devops.ibm.com/devops/#/toolchain/onboard) GitHub, Gerrit, Jenkins, uDeploy, Slack, Mural  
[GitHub enterprise](http://w3.devops.ibm.com/devops/#/toolchain/advanced/ghe) ... 150$/osoba/rok - portál - SCM, code review, trackování problémů, publikace a integrace  
Github free ... volná verze  
Gerrit ... volný webový nástroj na spolupraci vývojářů. Vývojáři vidí úpravy jiných a mohou je schválit/zamítnout. Spolupráce s SCM  
Slack ... 150$/osoba/rok - komunikační nástroj se spolupracovníky s mnoha možnostmi  
Mural ... Vizuální organizace myšlenek.

## Artifact repository

[Apache Archiva](https://archiva.apache.org/index.cgi)  
Nexus repository manager  
JFrog Artifactory  

## Automatizace integrace a nasazování (Continuous integration = CI, Continuous Deployment = CD)

[IBM UrbanCode (AnthillPro)](urbancode.html)  
[Jenkins](jenkins.html) / Travis  
[VSTS / Azure Devops](vsts.html) ... Visual Studio Team Services  
[Octopus](octopus.html) ... CD od Microsoft  
Buildbot — Python řešení na automatizaci kompilačních/test cyklů k validaci změn v kódu  
[Porovnání CI nástrojů](https://en.wikipedia.org/wiki/Comparison_of_continuous_integration_software)  

## Automatizace konfigurace a operací, management cloudu

Pure AS ... Kompletní řešení HW+SW pro vytváření a správu aplikačních serverů a aplikací (a samozřejmě nosných virtuálních serverů)  
Pure DB ... Kompletní řešení HW+SW pro vytváření a správu databází (a samozřejmě nosných virtuálních serverů)  
TPM - Tivoli Provisioning Manager ... Portál pro automatizaci instalací serverů a aplikací (TPM for Software, TPM for Images System x Edition, TPM Express for Inventory, TPM for Software distribution, IBM SmartCloud Cost Management/Patch management, IBM Cloud Management Suite for System z)  
[ICO - IBM Cloud Orchestrator](ico.html)  
OpenStack

## Automatizace instalace

cobbler ... řešení automatickou instalací linuxu  

### Orchestrace provisioningu VM a kontejneru

[Vagrant](vagrant.html)  
[Kubernetes](Kubernetes)  
Boxgrinder  
Docker  
Hashicorp  

## Automatizace administrace stanic - plánované úkoly

Tivoli Endpoint Manager - BigFix - vzdálené spouštění skriptů (healthchecky, opravy, deploye atd.)  
[RES - automation management](http://www.ressoftware.com/uk/product/res-automation-manager/features)  

## Configuration management

[Chef](chef.html) - Opscode Chef / [programování v Chef](chef-recipes.html)  
[Puppet](http://en.wikipedia.org/wiki/Puppet_%28software%29)  
Ansible  
[DSC](dsc.html) - MS Desired State Configuration  
Salt  
Vagrant  
[Redhat Spacewalk](http://spacewalk.redhat.com/)  
NuGet a Chocolatey ... balíčkovací systém a deployment služba na automatizaci konfigurace Windows  
[Porovnání CM nástrojů](https://en.wikipedia.org/wiki/Comparison_of_open-source_configuration_management_software)  

## Automatizace na základě události

Automatizace vyvolané na základě jistých událostí (eventů), jako třeba události v monitoringu - incidenty.

IPSoft  
[TSA](http://www-03.ibm.com/software/products/en/tivoli-system-automation) - Tivoli System Automation ... řešení pro správu automatizací pro operátory - webový portál nabízející spouštění automatizací (HA, performance) na základě pravidel  

## Cloud

IaaS - Infrastructure as a Service - automatizace datacentra - virtuální stroje, sítě  
SaaS - Software as a Service - automatizace aplikací - vytváření a managování aplikací  
PaaS - Platform as a Service - vytváření aplikačních řešení z komponent (Například BlueMix)  
Private cloud ... intranetový cloud (Například Pure atd.)  
Public cloud ... internetový cloud (Například SoftLayer, Amazon atd.)  
Hybrid cloud ... hybrid mezi Private a Public  

## Cloud platformy a abstrakce virtualizace

poskytují management objektů (virtuálních serverů, kontejnerů, disků, ...), nacenování ceny, oddělují účty (projekty) atd.

[OpenStack](https://wiki.openstack.org/wiki/Main_Page) ... OpenSource Cloud Computing platforma  
[Heat](https://wiki.openstack.org/wiki/Heat) ... Orches tracní engine, Heat template (v textové formě)  
[OpenWhisk](https://openwhisk.apache.org) ... abstrakce virtualizace bezserverových kontejnerů (Docker)  
VMware vSphere  
Kubernetes and Containers  
[IBM Cloud Private](icp.html)  
BlueMix Private ... Zjednodušený BlueMix ve vlastním datacentru  
Azure Stack ... zjednodušený Azure ve vlastním datacentru  
[Terraform](https://www.terraform.io) ... nástroj na managování konfigurace infrastruktury (pomocí chef, heat, ...)  

## Public cloud

[Přehled poskytovatelů na Wikipedia.org](https://en.wikipedia.org/wiki/Category:Cloud_computing_providers)  

[BlueMix](bluemix.html) ... IBM Cloud / BlueMix / [Softlayer](softlayer.html)  
[Azure](azure.html) ... Microsoft Azure  
[AWS](aws.html) ... Amazon AWS  
Rackspace  
[IBM Blue Box](https://www.blueboxcloud.com/products/blue-box-local) - Private Cloud as a Service - postaveny na OpenStack řešení, Bluemixu - Cloud-like prostředí v zákaznickém datacentru  

## Private cloud

[xCAT](https://sourceforge.net/p/xcat/wiki/Main_Page/) ... Extreme Cluster/Cloud Administration Toolkit
