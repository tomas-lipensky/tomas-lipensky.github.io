---
title: LINUX - Cluster
---

## Externí odkazy

[xCAT](http://www.alphaworks.ibm.com/tech/xCAT) - Extreme Cluster Administration Toolkit - kolekce Perlu a skriptů ksh atd. pro ovládání clusteru  
[CSM](http://www-1.ibm.com/servers/eserver/clusters/software/) Cluster System Management - způsob centrální správy clusteru  
[ECT](http://www.alphaworks.ibm.com/tech/ect4linux) Enhanced Cluster Tools - další funkce pro CSM  
[OSCAR](http://oscal.openclustergroup.org) - kolekce open source nástrojů pro clustering  
[LVS](http://www.linuxvirtualserver.org/) Linux Virtual Server Project - poskytuje load balancing  
(http://www-306.ibm.com/software/tivoli/products/sys-auto-linux)[Tivoli System Automation for Linux]  
[Linux-HA](http://www.linux-ha.org) - projekt poskytující Heartbeat a [fake](http://www.vergenet.net/linux/fake/) - IP takeover  
[Monit](http://www.tildeslash.com/monit/) - umožňuje spravovat, monitorovat a provádět akce  
[DRBD](http://www.drbd.org) - síťové zrcadlení disku  
Systémy souborů pro cluster: [Open Global File System](http://opengfs.sourceforge.net), [General Parallel File System for Linux](http://www-1.ibm.com/servers/eseerver/clusters/software/gpfs.html),  
[Journaled File System](http://www-124.ibm.com/developerworks/opensource/jfs/), [ext3](http://olstrans.sourceforge.net/release/OLS2000-ext3/)  

## Red Hat clustering

system-config-cluster  
`cluquorumd` ... Quorum daemon  
`clusvcmgrd` ... Service manager daemon  
`clurmtabd` ... Synchronizes NFS mount entries in /var/lib/nfs/rmtab with a private copy on a service's mount point  
`clulockd` ... Global lock manager (the only client of this daemon is clusvcmgrd)  
`clumembd` ... Membership daemon  
`/etc/cluster.xml`  
`clustat` ... Cluser Status  
`clufence` ... Cluster fence  
`/sbin/service clumanager start/stop`  
`/sbin/service cluster start/stop`
