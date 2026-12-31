---
title: Tivoli Workload Manager - maestro
---

## Status

`ps -ef| grep tws` ... vypíše procesy a uživatele jedoucího TWS klienta (mailman, writer, batchman, netman)

## Start/Stop

`/exploit/scripts/appli/StartStop/start_tws_client.ksh`  
`/opt/IBM/TWA/TWS/StartUp` ... nastartuje netman (network management process) + WAS – ekvivalent `conman start`. Na Windows ještě Tivoli Token Service  
`su - tws -c "conman start"` ... nastartuje TWS  
`su - tws -c "conman startappserver"` ... nastartuje WAS  
`su - tws -c "conman startmon"` ... nastartuje event monitor process  
`su - tws -c "conman stop,wait"`  
`su - tws -c "conman shut"`  

## Cesty

`%programFiles%/IBM/TWA/TWS`  
`/opt/Tivoli/TWS/twsadm`  
`/opt/IBM/TWA/TWS`  
`grep echec /opt/IBM/TWA/TWS/stdlist/2014.10.24/*` ... projde logy z 24. 10. 2014 a zjistí, který selhal  

## Architektura

master domain manager – generuje plán (běžně každých 24 h). Může být Backup MasterDM  
Domain Manager -  
FTA - Fault Tolerant Agent – agent, který získá plán na celý den  
Standardní – získává pokyny v daný čas, potřebuje spojení  
Extended agent – (FTA nebo standardní) specifický interface na ovládání aplikací (SAP, Datastage)  
Dynamic agent – agent, který má víc konektorů do aplikací  

## Komponenty

netman – master proces, má spojení  
batchman -  

[`/opt/IBM/TWA/TWS/bin/conman`](http://www.softpanorama.org/Admin/Tivoli/TWS/Reference/conman_commands.shtml)  
`%setsym 1`  
`%sj PRFIDB#@.@+state=ABEND` ... ukáže úkoly, jež skončily špatně  
`%sj SERVER@JOBSTREAM.JOB` ... ukáže úkol spuštěný na SERVER, který se jmenuje JOBSTREAM.JOB  
`%sj SICDB#BACKUP_ARCHIVE.ARCHIVE_LOG`  
`%sj SINICISIDB#PPJGIT05H.PPGITEXT2;info` ... ukáže, který skript se spouští  
`%sj PRFIDB#BACKUP_ARCHIVE.ARCHIVE_LOG;std` ... ukáže výstup skriptu

[`conman`](http://www.ibm.com/support/knowledgecenter/SSGSPN_8.6.0/com.ibm.tivoli.itws.doc_8.6/awsrgconmancmds.htm) `sc` ... (showcpus) seznam TWS domény (manažer a agenti) – kde je I J, ten název agenta běží na tomto stroji  
`conman unlink cpu=<CPUID>`  
`conman link cpu=<CPUID>`  
[`conman sj`](https://www.ibm.com/support/knowledgecenter/SSGSPN_9.3.0/com.ibm.tivoli.itws.doc_9.3/distr/src_ref/awsrgshowjobs.htm?lang=en) ... ukáže proběhlé úkoly  
`conman sj @#@` ... (showjobs) show jobs `*#*` ukáže seznam na všech nodech všech jobů  
`conman sj UP10#@` ... ukáže všechny úkoly na nodu UP10  
`sj UP10#@;info` ... ukáže všechny úkoly na nodu UP10 a zobrazí info o skriptu  
`conman sj @#@+state=abend` ... ukáže úkoly, jež skončily špatně  
`conman sf` ... (showfiles) ukáže soubory, které ovlivní joby – podmínku  
`conman shwodomain` ... ukáže informace o doméně  
`conman sr` ... (showresources) ukáže prostředky (proměnné, kterými se omezují joby)  
`conman ss` ... (showschedules) ukáže, jaké posloupnosti úkolů jsou definovány (schedules, job streams)  
`conman sp` ... (showprompts) ukáže prompty – kde job čeká na interakci  
`/opt/tws8.1/sched.txt`  
`/opt/tws8.1/prodsked`  
`/opt/tws8.1/jobs.txt`

## Agent

2 typy agentů – FTA (Fault Tolerant Agent) – získá plán na začátku dne a provádí tasky i když není spojení na server. Standard – potřebuje spojení. Taky Dynamic agent atd.
  
## Ostatní

`/opt/TWS/TWA/TWS/Symphony`  
`/opt/TWS/TWA/TWS/Sinfonia`  
Sinfonia – je tam uložen batch plán  
Symphony – uložen day plán  

## Composer

Spouští se pod uživatelem maestro

`composer help` ... help  
`composer help command` ... seznam příkazů  
`composer help add` ... nápověda k příkazu add  
`/opt/TWS/TWA/bin/composer dis cpu=PPRMS1` ... ukáže informace o Workstation PPRMS1  
`composer dis user=samae`  
`composer dis user=DOMAIN\user`  
`composer dis user=@#@twsadm@`  
`composer dis j=PRRMS1#RUFNPFCUPLD` ... informace o jobu na workstation  
`composer dis cal=OEM` ... ukáže kalendář  
`composer create soubor from s=SERVER#schedupe` ... vytvoří soubor s definicí  
`composer replace SOUBOR` ... přepíše aktuální definici novou ze souboru  
`composer dis [SCHEDULE,CPU,JOBS,JOB,RESOURCES,PROMPTS,PARMS,PARAMETERS,CALENDARS,USERS,WORKSTATION,DOMAIN,WORKSTATIONCLASS,WSCL,WS,J,JD,JOBDEFINITION,JOBSTREAM,JS,EVENTRULE,ERULE,VARTABLE,VT,VARIABLE,VB]`  

## Příklady

### Nahrání nového jobu

```bash
echo '
$JOBS
CPU#JOBNAME
  SCRIPTNAME "/test.sh"
  STREAMLOGON user
  DESCRIPTION "test job"
  TASKTYPE UNIX
  RECOVERY STOP
' > JOBNAME.txt
composer validate JOBNAME.txt
composer add JOBNAME.txt
```

**Vytvoření [SCHEDULE](http://www.ibm.com/support/knowledgecenter/SSGSPN_8.5.0/com.ibm.tivoli.itws.doc_8.4/srf_mst113.htm)**

```bash
echo '
SCHEDULE CPU#TEST
ON RUNCYCLE A "FREQ=WEEKLY;BYDAY=TU"
AT 1240
VALID FROM 10/18/2016
:
CPU#JOB1
  AT 1245
  
CPU#JOB2
  FOLLOWS JOB1
  
END
' > JOBNAME.txt
composer validate JOBNAME.txt
composer add JOBNAME.txt
conman sbs CPU#TEST # submit schedule
conman ss CPU#TEST # show schedule
conman sj CPU#TEST.@ # list of all  jobs
conman sj CPU#TEST.JOB1 info # more info about job
conman rr CPU#TEST.JOB1 # rerun
conman sbj CPU#job1 #submit job
conman sj CPU#JOBS.JOB #show job which was submited outside schedule
conman sbj CPU#job1 into=CPU#TEST alias=CPU1_1 #submit job into submited schedule
conman cs CPU#TEST # cancel schedule
conman ss CPU@TEST(1234 10/18) ... show schedule from exact run
conman set 1; ss CPU#JOBS.JOB ... shows job from yesterday
conman sj @#65798 sin std ... shows single output from last run of job run #65798
conman kill CPU#TEST # kills the job
conman confirm CPU#TEST.JOB1 SUCC # změní status na jaký chci
conman ap CPU#TEST.JOB2 ... alter priority
conman deldep CPU#TEST.JOB2 follows CPU#TEST.JOB1 ... delete dependency
```

## Instalace

[`twsinst`](https://www.ibm.com/support/knowledgecenter/en/SSRULV_9.3.0/com.ibm.tivoli.itws.doc_9.3/zos/src_inst/eqqi1custlersz.htm) `-new -uname TWS_user -password qaz12qaz -jmportssl false -jmport 31114 -inst_dir "c:\Program Files\IBM\TWA\TWS_user"` ... instalace FTA (TWS agenta)  
[`wdinstsp`](http://www-01.ibm.com/support/docview.wss?uid=swg21646575) ... jiná tichá instalace
