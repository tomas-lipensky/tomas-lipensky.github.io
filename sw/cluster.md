---
title: VCS - Veritas Cluster Server
---

## Externí odkazy

[Veritas Cluster Architecture](http://www.blacksheepnetworks.com/security/resources/veritas-cluster/veritas_cluster.htm)  
[Veritas Cluster Cheat sheet](http://www.blacksheepnetworks.com/security/resources/veritas-cluster/veritas_cluster_cs.htm)  
[Veritas Cluster Tasks](http://www.blacksheepnetworks.com/security/resources/veritas-cluster/veritas_cluster_tasks.htm)  
[Veritas Cluster Cheat sheet](http://www.datadisk.co.uk/html_docs/veritas/veritas_cluster_cs.htm)  
[\[pdf\] - Basic VCS Commands](http://eval.veritas.com/downloads/van/vcs_quickref.pdf)  

## Info o clusteru

`hastatus -summary` ... přehled skupin resourceů, nodů a jejich stav + seznam chybných resourceů  
`hares -list` ... seznam resourceů  
`hares -dep RESOURCE` ... ukáže závislosti RESOURCE  
`hagrp -list` ... seznam skupin resourceů – skupin služeb  
`hagrp -display SKUPINA` ... výpis parametrů skupiny služeb SKUPINA  
`hagrp -resources SKUPINA` ... ukáže seznam resources skupiny služeb SKUPINA  
`hagrp -state SKUPINA` ... ukáže stav skupiny služeb SKUPINA  
`haclus -display` ... informace o parametrech clusteru  
`haclus -value PARAMETR` ... ukáže konkrétní parametr  
`hauser -display` ... ukáže uživatele  
`hasys -list` ... seznam stavů systémů v clusteru  
`hasys -state` ... ukáže stav systémů v clusteru  

## Start/stop clusteru

`hastart` ... spustí cluster  
`hastart -stale` ... spustí cluster a lokální konfiguraci zkopíruje na "osvědčenou"  
`hastart -force` ... spustí cluster s "osvědčenou" konfigurací  
`hastop -local` ... zastaví cluster, ale nechá běžet aplikace  
`hastop -local -evacuate` ... zastaví cluster a převede služby na jiný node  
`hastop -all -force` ... zastaví cluster na všech nodech  

## Operace s Clusterem

`hares -clear RESOURCE -sys NODE` ... vyčištění statusu resourceů RESOURCE na nodu NODE  
`hagrp -online RESOURCE_GRP -sys NODE` ... nastartování skupiny resourceů RESOURCE_GRP na nodu NODE  
`hagrp -offline RESOURCE_GRP -sys NODE` ... ukončení skupiny resourceů RESOURCE_GRP na nodu NODE  
`hagrp -switch SKUPINA -sys NODE` ... přehodí skupinu služeb SKUPINA na node NODE  
`hagrp -clear RESOURCE_GRP NODE` ... vyčistí špatné události všech špatných resourceů ve skupině RESOURCE_GRP na nodu NODE  
`hagrp -enableresources SKUPINA` ... povolí resourcy ve SKUPINĚ  
`hagrp -disableresources SKUPINA` ... zakáže resourcy ve SKUPINĚ  

## Konfigurace clusteru

`haclus -modify JMENO_PARAMETRU HODNOTA` ... změní hodnotu parametru  
`hauser -[addupdate|delete] UZIVATEL` ... přidání, modifikace, smazání uživatele  
`hasys -[add|delete] SYSTEM` ... přidá/odebere systém do/z clusteru  
`hasys -modify SYSTEM PARAMETR` ... modifikuje nastavení systému  

## Konfigurační soubory clusteru

`/etc/llthosts`  
`/etc/VRTS/conf/config`  

## Logy clusteru

`/var/adm/messages`  
