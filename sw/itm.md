---
title: IBM Tivoli Monitoring
---

Konkurence ITM: [BMC Patrol Agent](https://communities.bmc.com/communities/thread/56418), Nagios, Xymon, [Zabbix](http://www.zabbix.com/) ...  
[Tipy a vychytávky ITM](https://www.ibm.com/developerworks/community/blogs/jalvord/?sortby=0&maxresults=50&lang=en)  
[produktové kódy ITM](http://www-01.ibm.com/support/docview.wss?uid=swg21265222) – zkratky pro jednotlivé agenty ITM  

## Tivoli DM Monitor

Tivoli Distributed Machine Monitor

### Start/stop/status

`/opt/Tivoli/lcf/dat/1/lcfd.sh start` ... start  
`/opt/Tivoli/lcf/dat/1/lcfd.sh stop` ... stop  
`ps -ef | grep -i dm_ep_engine` ... status  
`ps -ef | grep lcf`

#### konfigurace/logy

`/opt/Tivoli/lcf/dat/1/conf/`[`LGE_generique_Process.conf`](LGE_generique_Process.conf.md) ... konfigurace monitorování procesů
`/opt/Tivoli/lcf/dat/1/conf/`[`LGE_generique_Disk.conf`](LGE_generique_Disk.conf.md) ... konfigurace monitorování disku
`/opt/Tivoli/lcf/dat/1/conf/`[`LGE_unix_checkErrpt.data`](LGE_unix_checkErrpt.data.md) ... konfigurace monitorování errpt (syntaxe `EXCLUDE=AAAAAA#AAAABB#...`)  
`c:\ProgramFiles\tivoli\lcf\dat\1\conf\conf\`[`LGE_windows_eventlog.data`](LGE_windows_eventlog.data.md) & [`LGE_windows_eventlog_NortonAntivirus.conf`](LGE_windows_eventlog_NortonAntivirus.conf.md) ... Windows NT Event monitor  
`c:\ProgramFiles\tivoli\lcf\dat\1\conf\conf\`[`LGE_windows_eventlogtime.data`](LGE_windows_eventlogtime.data.md) & [`LGE_windows_eventlogtime_EventType.conf`](LGE_windows_eventlogtime_EventType.conf.md) ... EventLog Time Monitoring  
`c:\progra~1\tivoli\lcf\dat\1\conf\`[`LGE_filefilter_filefilter.data`](LGE_filefilter_filefilter.data.md) & [`LGE_filefilter_filefilter.conf`](LGE_filefilter_filefilter.conf.md) ... file filter monitor  
`conf\LGE_generique_Service.conf` ... konfigurace služeb  
`conf/`[`LGE_files_fileage.data`](LGE_files_fileage.data.md) ... age of files  
`C:\tiv\lcf\dat\1\conf`[`LGE_services_dns.data`](LGE_services_dns.data.md) & [`LGE_services_dns.conf`](LGE_services_dns.conf.md) ... DNS server check  
`conf/`[`LGE_preventive_aixchecking.data`](LGE_preventive_aixchecking.data.md) ... memory usage  
`conf/`[`LGE_unix_cpuaverage.data`](LGE_unix_cpuaverage.data.md) ... CPU usage  
`touch /opt/Tivoli/lcf/dat/1/tmp/LGE_unix_checkErrpt.flag` ... dokud existuje, tvoří se log soubor LGE_unix_checkErrpt.log s logováním konfigurace a událostí  
`tail -60 /opt/Tivoli/lcf/dat/1/tmp/LGE_generique_Disk.events`

### ITMv5

ITMv5 má javové endpointy. Lze na nich spouštět Javaskripty.

#### Start/stop/status

`/opt/Tivoli/lcf/dat/1/lcfd.sh start` ... start
`/opt/Tivoli/lcf/dat/1/lcfd.sh stop` ... stop
a pak zabit zbývající jedoucí procesy  
`ps -ef | grep -i dmunix` ... status
`ps -ef | grep lcf`

#### konfigurace/logy

`/opt/Tivoli/lcf/dat/1/LCFNEW/Tmw2k/Unix/TSA_process.param` ... konfigurace monitorování procesů
`/opt/Tivoli/lcf/dat/1/LCFNEW/Tmw2k/Unix/TSA_DMXFileSystem.param` ... konfigurace monitorování disku
`/opt/Tivoli/lcf/dat/1/LCFNEW/Tmw2k/Unix/TSA_Maintenance_Mode.param` ... konfigurace [maintenance flagu](http://d12db054.de.ibm.com/q_dir/qmx/wes/qc4pl.nsf/procnum/WES-PRD-00632)  
`/opt/Tivoli/lcf/dat/1/LCFNEW/Tmw2k/Unix/TSA_file_filter.param.sample` ... filefilter – monitorování log souborů  
`/LCFNEW/Tmw2k/bin/TSA_AllStartedServices.param`  
`/LCFNEW/Tmw2k/bin/TSA_Free_Disk_Space.param`  
`/LCFNEW/Tmw2k/bin/TSA_process.param`  
`TSA_FileExist.conf.sample` ... file exist monitor  
`/opt/Tivoli/lcf/dat/1/LCFNEW/AMW/logs/msg_dmxengine.log` ... logy Tivoli  
`grep file_filter /opt/Tivoli/lcf/dat/1/LCFNEW/AMW/logs/msg_dmxengine.log` ... soubory s filefiltry, které se alertovaly  

#### Infrastruktura ITMv5
  
ITM klient  
|  
Gateway  
|
TMR Server (Tivoli management region) ... hlavní server – TDW
|  
TEPS (DB) (Tivoli Enterprise Portal Server)  
|  
TEP (Tivoli Enterprise Portal)  

### ITMv6

[ITMv6.1](http://www.softpanorama.org/Admin/Tivoli/ITM/index.shtml) je přejmenovaný produkt Omegamon. Omegamon převzalo IBM od firmy Candle, kterou IBM ovládlo v roce 2004. Komunikace probíhá pomocí SOAP protokolu.

#### Start/Stop/Status

`CANDLEHOME='/opt/IBM/ITM'`  
`/opt/IBM/ITM/bin/itmcmd agent -f stop all` ... zastaví agenty  
`/opt/IBM/ITM/bin/itmcmd agent start all` ... nastartuje agenty  
`/opt/IBM/ITM/bin/itmcmd -o INSTANCE agent stop AGENT_CODE` ... zastaví konkrétního agenta  
`/opt/IBM/ITM/bin/itmcmd -o INSTANCE agent start AGENT_CODE`  
`/bin/ksh -c '/opt/IBM/ITM/bin/itmcmd agent -o db2inst2 start ud'` ... start ud agenta (DB2)  
`itmcmd audit -h /opt/IBM/ITM -l both` ... vyčistí ITM logy  
`itmcmd help` ... help  
`/etc/rc.tma1`  
`/opt/IBM/ITM/bin/cinfo -r` ... status agentů  
`cat /opt/IBM/ITM/config/.ConfigData/RunInfo` ... status agentů  
`/opt/IBM/ITM/bin/itmcmd agent start XXXX` ... ITMv6, podrobnosti v `/etc/rc.itmX`  
`ps -ef | grep ITM` ... status  
`kuxagent` ... monitoring CPU + SRM (AIX)  
`kpxagent` ... 2. část SRM (AIX)  
`k03agent` ... errpt + maintenance flag  
`k26agent` ... FS + procesy  
`klzagent` ... CPU + SRM (Linux)  
`koqagent.exe` ... MSSQL agent (`$candlehome/tmaitm6_x64/corrupt .str` ... situation files)  
`/opt/IBM/ITM/aix526/ud/bin/kuddb2 GP1P02IDSD02_db2inst1` ... DB2 agent  
`/usr/bin/su - db2inst2 -c "/bin/ksh -c '/opt/IBM/ITM/bin/itmcmd agent -o db2inst2 stop ud'"` ... stop ud agenta (DB2 monitoring)  

#### konfigurace/logy

`/opt/IBM/ITM/config/.ConfigData/k<xx>env` ... konfigurace agenta  
`/opt/IBM/ITM/CONFILES=C:\IBM\ITM\CONFILES`  
`/opt/IBM/ITM/CONFILES/ufs_all_configured.loc` ... konfigurace monitorování disku
`/opt/IBM/ITM/CONFILES/ups_all_configured.loc` ... konfigurace monitorování procesů
`C:\IBM\ITM\CONFILES\`[`Service.cfg`](Service.cfg.md) ... konfigurace monitorování služeb (Win)  
`C:\IBM\ITM\CONFILES\`[`FS.cfg`](FS.cfg.md) ... konfigurace monitorování disku (Win)  
`C:\IBM\ITM\CONFILES\`[`Process.cfg`](Process.cfg.md) ... konfigurace monitorování procesů (Win)  
`/opt/IBM/ITM/CONFILES/gsma_errpt_monitoring.param` ... nastavení alertování errpt  
`/opt/IBM/ITM/CONFILES/maintenance.cfg` ... nastavení [Maintenance window](http://d12db054.de.ibm.com/q_dir/qmx/wes/qc4pl.nsf/procnum/WES-PRD-00654?OpenDocument#_Section3)  
`lsitab -a | grep tma`  
`rctma1:2:wait:/etc/rc.tma1 > /dev/console 2>&1 # Tivoli Management Agent`
`$candlehome/config/kcirunas.cfg` ... konfigurace ITM, pod jakým uživatelem poběží jaký agent. `$candlehome/bin/UpdateAutoRun.sh` přepíše pak startup skripty  

#### Infrastruktura ITMv6

ITM agent (Tivoli Enterprise Monitoring Agent )  
|  
RTEMS (Remote TEMS) - analogie Gateway v ITMv5  
|  
Hub TEMS (Tivoli Enterprise Monitoring Server) ... hlavní server – TDW (DB) (Tivoli Data Warehouse) – Customer reporting tool  
|  
+- TEC (Tivoli Enterprise Console)  
|  
TEPS (DB) (Tivoli Enterprise Portal Server)  
|  
TEP (Tivoli Enterprise Portal)  

### TMR (TEMS) server

**TMR server - endpoint health check - viz SMI Information Server**  

`/usr/local/Tivoli/bin/aix4-r1/bin` ... binárky TMR  
`$DBDIR/???/logs` ... logy  
[`wdmcmd -e ANT_bckinfups1 -stop`](http://publib.boulder.ibm.com/tividd/td/ITM/SH19-4569-03/en_US/HTML/dmumst148.htm#idx304) ... zastaví (nastartuje) ITM na endpointu z TMR  
[`wdmlseng -e Endpoint`](http://publib.boulder.ibm.com/tividd/td/ITM/SH19-4569-03/en_US/HTML/dmumst159.htm#idx326) ... vylistuje seznam resource na endpointu  
[`wdmmngcache -m INF_frmpqmn00srb2xm -l -v`](http://publib.boulder.ibm.com/tividd/td/ITM/SH19-4569-03/en_US/HTML/dmumst161.htm#idx330) ... ukáže (`-d` smaže) (`-v` rozšířený) status endpointu z cache historie  
`wep help` ... nápověda k wep  
`wep ls` ... seznam endpointů  
`wep ls -g B14_b14gw01-b14-gaw` ... seznam všech endpointů na node GW  
`wep SLD_lefgateway` ... informace o nastavení endpointu  
`wep INF_fremop2csxprx01 status` ... vypíše aktuální status endpointu  
`wlookup -aLr Endpoint` ... ukáže seznam všech endpointů  
`wlookup -ar Gateway` ... ukáže seznam všech GW  
`wlookup -ar ManagedNode` ... seznam manageovaných nodů  
`wepstatus -g INF_frmpqmn00srb2xm-all-gaw` ... seznam všech endpointů na dané GW a jejich status  
`wepstatus Endpoint` ... ukáže status endpointu, GW atd.  
[`wgateway`](http://publib.boulder.ibm.com/tividd/td/framework/SC32-0806-01/en_US/HTML/ref115.htm#idx519) ... vylistuje seznam GW  
`wgateway GW describe` ... ukáže parametry GW  
`wgateway logstatus` ... status logování na GW  
`wgateway start/stop/restart` ... startuje/stopuje/restartuje Tivoli GW  
[`odadmin`](http://publib.boulder.ibm.com/tividd/td/framework/SC32-0806-01/en_US/HTML/ref47.htm) `help` ... nápověda  
`odadmin odlist` ... ukáže seznam objektových dispatcherů (manageovaných nodů)  
`odadmin shutdown 1111` ... zastaví ITM dispatcher číslo 1111  
[`wrunprb "*" "*" "*" ZJ0_zj0gw01`](http://publib.boulder.ibm.com/tividd/td/dist_mon/commands_362/en_US/HTML/wrunprb.htm) ... spustí všechny testy na endpointu  
[`wstopeng ZJ0_zj0gw01`](http://publib.boulder.ibm.com/tividd/td/dist_mon/GC31-8382-04/en_US/HTML/usems219.htm) ... zastaví Tivoli Distributed Monitoring na endpointu a uloží jeho stav  
[`wadminep -h`](http://publib.boulder.ibm.com/tividd/td/framework/SC32-0806-01/en_US/HTML/ref59.htm) ... nápověda k příkazu  
`wadminep ENDPOINT view_directory /opt/IBM/ITM/CONFILES` ... vylistuje adresář na ENDPOINTu  
`wadminep ENDPOINT view_file /opt/IBM/ITM/CONFILES/ufs_all_configured.loc` ... vypíše obsah souboru na ENDPOINTu  
`wadminep ENDPOINT get_file LCFNEW/Tmw2k/Unix/TSA_OracleTablespacesAuto.param abcd` ... zkopíruje soubor z ENDPOINTu do souboru abcd  
`wadminep ENDPOINT remove_file /tivoli_ep_A/opt/Tivoli/lcf/inv/SCAN/core` ... smaže soubor na ENDPOINTu  
`telnet 1.2.3.4 9495` (`nc -vz -w3 -n 1.2.3.4 9495`) ... otestuje, zda je otevřený port 9495, na kterém endpoint poslouchá  
`tacmd listsystems` ... seznam manageovaných agentů a jejich status  
`tacmd login -s SERVER -u sysadmin -p HESLO -t 1340`  
`tacmd cleanms`  
`tacmd getdeploystatus`  
`tacmd getfile`  
`/opt/IBM/ITM/bin/tacmd putfile`  
`tacmd listsit -d ; -n -m ab0_fraspar30case:NT`  

#### Logy

`/usr/OV/log/trapd.log` ... logy Heartbeat na netview serverech
