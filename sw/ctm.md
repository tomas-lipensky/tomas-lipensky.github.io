# BMC Control-M

Control-M používá tabulky úkolů. V každé tabulce úkolů jsou nadefinovány úkoly. Každá tabulka má také přiřazeno daily name (název časovače).
Pro každý časovač je nadefinována funkce "new day" (nový den), kdy se mohou aktivovat znova úkoly z tabulky.
Když úkol splní časovací kritérium (scheduling criteria), tak se vloží do časové tabulky (scheduling table).
Když úkol v časové tabulce splní aktivační kritérium, tak se spustí (active job).

## Agent

### Status

`ctmping`  
`ag_ping` ... pingne server (node) – zjistí, zda funguje spojení  
`$CTMAGENT/scripts/ag_diag_comm` ... diagnostika agenta, ukáže část nastavení, server, atd.  

### Start/Stop

`$CTMAGENT/scripts/start-ag -p ALL -u ctmagent`  
`$CTMAGENT/scripts/shut-ag -p ALL -u ctmagent`  

### Ovládání

`ctmpsm -TABLE -LISTTABLE "*"` ... vypíše všechny tabulky úkolů a názvy časovače (daily name)  
`ctmpsm -TABLE -LISTJOBS 28` ... seznam úkolů v časové tabulce č. 28 (z `ctmpsm -TABLE -LISTTABLE`)  
`ctmpsm -LISTAJFTAB EXPORT-DAILY-APAC` ... seznam jobů konkrétní tabulky a jejich stav v časové tabulce  
ctmpsm -LISTALL ALL  
`ctmpsm -LISTALL ALL | grep 20141114` ... vypíše všechny joby na daný den  
`ctmpsm -LISTJOB WAITTIME -SORT ORDERID` ... vypíše všechny joby ze schedule table, které čekají na správný čas  
`ctmpsm -LISTSYSOUT 00000fa6` ... vypíše obsah sysout pro job 00000fa6  
`ctmpsm -LISTFULLDETAILS 00000fa6` ... vypíše parametry jobu  
`ctmpsm -UPDATEAJF 00000f7b HOLD` ... uspí job (FREE – uvolní, RERUN, ...)  
`ctmpsm -UPDATETABLE EXPORT-DAILY-APAC HOLD`  
`ctmkilljob -ORDERID 00000cay` ... ukončí job  
`ctmorder -TABLE EXPORT-DAILY-APAC -name Purge_CPD -odate odate -FORCE y`  
`ctmudly -DAILY_NAME APACPPW` ... seznam úkolů pro UserDaily (časovač) APACPPW a jejich status  

### Konfigurace

`export CONTROLM="/bmc/ctmagpp/ctm/"`  
`export IOA_HOME=$CONTROLM`  
`export LIBPATH="$LIBPATH:CONTROLM/exe"`  
`export PATH="$PATH:CONTROLM/exe"`  
`$CTMAGENT/data/OS.dat` ... konfigurace parametrů operačního systému  
`$CTMAGENT/data/CONFIG.dat` ... konfigurace parametrů Control-M agenta  

### Server

ctm_menu  
ctmping  
`ctmsetown` ... konfigurace vlastníka procesů na "remote host"  
`ctmhostmap` ... seznam "remote host"  
`ctmloadset` ... reportování CPU prostředků na load balancovaných nodech  
`CTMLOG LIST 20141108 0900 20141108 2300` ... vylistuje logy od 8. 11. 2014 9:00 do 23:00  
`CTMSCHEDT` ... ukáže schedulovací tabulku a DAILYNAME  
`ctmudly -DAILY_NAME A2MPP -odate 20141109` ... ukáže, jaké úkoly jsou naplánované na 9. 11. 2014  
`emreportcli` ... vyexportuje reporty z EM Report Facility (alerty)  
`em ctl` ... ovládání komponent EM
