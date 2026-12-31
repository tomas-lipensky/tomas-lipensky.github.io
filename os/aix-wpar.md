---
title: AIX - WPAR
---

## WPAR – Workload Partition

`mkwpar -n wpar1 -N interface=en1 address=10.1.1.81` ... vytvoří WPAR `wpar1` s IP `10.1.1.81` na síťovce `en1` a LV pro WPAR  
`startwpar` ... nastartuje WPAR  
`lswpar` ... vypíše WPARy  
`clogin wpar1` ... připojí se k WPARu  
`syncwpar` ... synchronizuje filesety globálního prostředí hostitelského systému s hostovaným WPARem  
`chwpar -R shares_CPU=20 wpar1` ... přiřadí WPARu max. 20 % procesoru  
`stopwpar` ... zastaví WPAR  
`rmwpar` ... smaže WPAR  
