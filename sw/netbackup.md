---
title: Veritas - NetBackup
---

## Externí odkazy

[Informace na Veritas NetBackup Cheat Sheet](http://www.datadisk.co.uk/html_docs/veritas/veritas_netbackup_cs.htm#tape)  
[Přehled příkazů i s popisy](http://www.pcs-computing.com/support/nb_daemons.html)  
[NetBackup tipy](http://www.bettssoftware.com/docs/tips-netbackup.html)  
[NetBackup Help](http://uk.geocities.com/cochranejwink/nbu.html)

## Logy, chyby, joby, úkoly

`/usr/openv/netbackup/logs` ... logy  
`/usr/openv/netbackup/bin/bpdbjobs` ... job status  
`bpdbjobs -report` ... vypíše úlohy za 3 dny  
`bpdbjobs` ... práce s úlohami  
`bperror -statuscode 240`  
`bpclntcmd -self` ... ukáže, kdo věří klientovi  
`bpclntcmd -pn` ... ukáže, komu věří backup klient  
`bpclntcmd -hn` ... ukáže IP adresu master serveru  
`bpclntcmd -ip` ... ukáže jméno serveru  

## Pásky, média

`bpmedialist -ev PSA226`  
`vmquery -m PSA226`  
`vmpool -listall` ... Listing Properties of the Volume Pools  
`tpconfig -d` ... ukáže všechny páskové mechaniky  
`tpconfig -d` ... vypíše konfiguraci mechanik páskového robotu  
`tpclean -L` ... seznam mechanik a definic k čištění  
`tpclean -C Drive4` ... čištění mechaniky s názvem Drive4  
`xnb` ... device management  
[`vmoprcmd`](https://forums.symantec.com/syment/board/print?board.id=21&message.id=26223&format=one) `-d` ... informace, zda je páska v mechanice  
`vmoprcmd -down|up|reset cislo_mechaniky` ... operace na mechanice (i další)  
`/usr/openv/volmgr/bin/vmoprcmd -reset 1` ... restartuje mechaniku 1  
`/usr/openv/volmgr/bin/vmoprcmd -up 1` ... zapne mechaniku 1  
`vmoprcmd -d ds` ... List the tape drive status  
`vmoprcmd -d pr` ... List the pending requests  

`vmupdate -recommend -rt tld -rn 0`  

## Záloha, obnovení

`bpbackup -c DAILY_FULL_L1000B -h ar0003p -i`  
`/usr/openv/netbackup/bin/bb` ... text based backup/restore  
`/usr/openv/netbackup/bin/xbp` ... GUI (X11) backup/restore  
`/usr/openv/netbackup/bin/bpadm` ... text based administration  
`/usr/openv/netbackup/bin/jnbSA` ... NetBackup DataCenter (complete administration, GUI, Java)  
`/usr/openv/netbackup/bin/jbpSA` ... backup, restore (GUI, Java)
