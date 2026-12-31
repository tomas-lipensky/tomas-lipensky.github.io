---
title: Windows
---

## Externí odkazy

[Codeplex](https://www.codeplex.com/) – opensource projekty na Microsoft produkty

## Interní odkazy

[CMD a .bat soubory](bat)  
[Powershell](powershell)  
[registry](win-registry), WER dumpy, ..  
[Defender](win-defender), inTune, ..  
[Powershell](ps)  
[Debugging](win-debug) aneb hledání chyb  

## Verze

Verze se stejným jádrem

XP a 2003  
7 a 2008  
8 a 2012  
10 a 2016 (2016 má negrafickou variantu instalace – [Server Core](https://docs.microsoft.com/en-us/windows-server/administration/server-core/what-is-server-core))  

## Administrační nástroje

RSAT – Remote Server Administration Tools ... Sada nástrojů na vzdálenou konfiguraci MS služeb (AD, ...)  
`Invoke-Expression (New-Object Net.WebClient).DownloadString('http://bit.ly/Win10RSATinstall2')` ... nainstaluje RSAT  
Windows Admin Center ... Web UI na správu vzdálených Windows systémů (konzole, vzdálená plocha, nastavení)  
[WSL](https://www.linux.com/blog/learn/2018/2/how-get-started-using-wsl-windows-10) – Windows Subsystem for Linux ... virtuální Linux prostředí ve Windows  
[Sysinternals](https://docs.microsoft.com/en-us/sysinternals/downloads/) – doplňující nástroje na administraci Windows, i CLI utility  
[Dependency walker](http://www.dependencywalker.com/) – ukáže závislosti knihoven

## Konfigurační soubory

`C:\WINDOWS\system32\drivers\etc\hosts` ... nastavení lokálního překladu jmen (jako DNS)

## Proměnné

`echo %username%` ... jméno uživatele

## Debugging nástroje

[Image File Execution Options](https://gooroo.io/GoorooTHINK/Article/17352/Image-File-Execution-Options-Good-Evil-Fun/28441#.W-wCDfZFyUl) ... volba registru pro spouštění debuggeru při spouštění konkrétního spustitelného souboru, detaily viz [stránka Windows registru](win-registry)

### Správce balíčků

`winget` ... pouze pro pracovní stanice  
`chocolatey list --local` ... seznam nainstalovaných  
`choco install azure-pipelines-agent` ... instalace  
`choco upgrade azure-pipelines-agent` ... upgrade  
`choco uninstall azure-pipelines-agent` ... odinstalace  

## Připojení, sezení (session), vzdálené spouštění

`mstsc` ... remote desktop – vzdálená plocha  
`mstsc /v:10.1.0.4` ... připojení ke vzdálenému počítači 10.1.0.4  
`quser` ... ukáže aktuálně připojené uživatele  
`logoff` ... odpojení aktuálního sezení (vypne spuštěné programy)  
`net session` ... ukáže, jací uživatelé jsou připojeni  
`qwinsta` ... (Query WINdows STAtion) ukáže všechna současná připojení  
`rwinsta` ... (Reset WINdows STAtion) přeruší aktuální či cizí spojení

### Připojení k příkazové řádce z Linuxu

[winexe](http://rpm.pbone.net/index.php3/stat/4/idpl/21768497/dir/redhat_el_6/com/winexe-1.00-2.2.x86_64.rpm.html) -U DOMAIN/USERNAME%PASSWORD //MACHINEIP "cmd.exe"  
`echo -ne '\n' | winexe -U DOMAIN/USERNAME%PASSWORD //MACHINEIP "powershell echo ahoj"`  
Lze použít i pro [kopírování](http://blog.jazzpod.co.uk/winexe-the-linux-psexec/)  

## Příkazy – binárky (ne cmd, ps) v \windows\System32

[Řádkové příkazy Windows](http://www.samuraj-cz.com/clanek/radkove-prikazy-windows/)  
`attrib *.* -s -h /s /d` ... zruší přepínač souboru system (-s) a hidden (-h) pro všechny soubory a adresáře (/d) v adresáři a podadresářích (/s)  
`certutil -p HESLO -importPFX certifikat.pfx` ... import PFX certifikátu do klíčenky LocalMachine\My  
`cscript` ... interaktivní textová správa Windows  
[`diskshadow -s aaa.cmd`](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/diskshadow) ... vytvoří nový disk z existujícího adresáře  
`fsutil hardlink create new-file existing-file` ... vytvoří hard link  
[`handle`](https://docs.microsoft.com/en-us/sysinternals/downloads/handle) ... ukáže, které procesy mají otevřené (zamčené) které soubory  
`manage-bde.exe -protectors -add c: -TPMAndPIN 123456` ... přidá dodatečný PIN pro BitLocker enkrypci disku  
`manage-bde -status` ... status enkrypce, detaily  
`manage-bde -changepin c:` ... změna PIN  
`manage-bde -protectors -add c: -TPM` ... zapne pouze TPM  
`mklink c:\path\to\symlink c:\target\file` ... vytvoří symbolický link na soubor  
`mklink /d c:\path\to\symlink c:\target\file` ... vytvoří symbolický link na adresář  
`msconfig` ... konfigurace programů, které se spouští při startu windows  
`msinfo32` ... info o windows  
`net helpmsg 2` ... informace o exit kódu 2 (`$LASTEXITCODE`)  
`net time \\dc.domain.local /set /y` ... synchronizace času s NTP serverem  
`net session` ... ukáže, jací uživatelé jsou připojeni  
`net statistics workstation` ... informace o běhu systému (uptime, počet session, síťových dat..)  
`net stop scheduler` ... zastaví službu scheduler  
`net user Guest` ... ukáže informace o uživateli (kdy se naposledy připojil, informace o heslu atd)  
`NET USER JMENO HESLO /ADD` ... přidání uživatele  
`NET USER JMENO` ... vypíše info o uživateli  
`NET USER JMENO HESLO` ... změní heslo uživatele  
`netsh interface ip show config` ... ukáže IP konfiguraci  
`netsh interface ip set address "Local Area Connection" static 192.168.0.10 255.255.255.0 192.168.0.254` ... nastavení IP adresy  
`netsh interface ip set address "Local Area Connection" dhcp` ... nastaví automatické DHCP  
`netsh interface ip set dns name="Wireless Network Connection" source=static addr=192.168.1.200 register=PRIMARY` ... nastavení primární DNS  
`netsh interface ip add dns name="Wireless Network Connection" addr=192.168.1.5 index=2` ... nastavení sekundární DNS  
`netsh interface dump > mycfg.dat` ... provede export síťové konfigurace do souboru  
`netsh interface dump > mycfg.cmd` ... dump – příkazy  
`netsh exec mycfg.dat` ... obnoví síťovou konfiguraci ze zálohy dump  
`netsh firewall set portopening tcp 445 smb enable` ... povolí port 445 na firewallu  
`netsh advfirewall firewall delete rule name=all protocol=tcp localport=21` ... smaže pravidlo  
`netsh firewall set opmode disable` ... vypne firewall  
`netsh firewall set opmode enable` ... zapne firewall  
`netsh wlan show settings` ... ukáže konfiguraci wifi  
`netsh wlan connect ssid="mySSID" name="WLAN-Profil1"` ... připojí se k wifi  
`netsh interface portproxy add v4tov4 listenport=8102 listenaddress=9.228.18.55 connectport=8102 connectaddress=15.1.22.143` ... port forwarding lokálního portu 9.228.18.55:8102 na 15.1.22.143:8102  
`netsh advfirewall firewall dump` ... ukáže nastavení rozšířeného firewallu  
`openfiles` ... ukáže otevřené soubory  
`gpresult /v` ... seznam politik (policies GPO)  
`sc queryex type= service state= all` ... seznam všech služeb (z CMD ne PWSHELL)  
`sc qc "IBMWAS70Service - X3_01_I"` ... vypíše podrobnosti o službě  
`SC CONFIG "IBMWAS70Service - X3_03_I" binPath= "D:\WebSphere\AppServer\bin\wasservice.exe X3_03_I"` ... změní příkaz pro práci se službou  
`sc config "IBM Cognos:9301" start= disable` ... vypne autostart (disable, auto, demand)  
`sc stop schedule` ... vypne task scheduler (stop, start)  
[`schtasks`](http://www.howtogeek.com/51236/how-to-create-modify-and-delete-scheduled-tasks-from-the-command-line/) `/query` ... scheduler – ukáže naplánované úkoly  
`schtasks /create /ru "System" /tn MujTask /tr "powershell -noninteractive Get-Date > C:\cas.txt" /sc once /ST 23:59 /F /V1 /Z` ... naplánuje job na půlnoc  
`& schtasks /run /tn MujTask` ... spustí naplánovaný job okamžitě  
`secpol.msc` ... security policy  
`services.msc` ... Správa služeb  
`start a.html` ... spustí soubor výchozí aplikací  
`systeminfo` ... informace o hardwaru, OS a jak dlouho jede (uptime)  
`taskkill /F /PID 1234` ... ukončí násilně proces s PID 1234  
`tasklist /v | find "SERVICE"` ... detailní výpis procesů, vybere jen řádky obsahující slovo SERVICE  
`taskmgr` ... seznam procesů, které běží, možno vyvolat shift-ctrl-esc  
`typeperf "\\Server1\Processor(_Total)\% Processor Time"` ... ukáže využití procesoru v textovém režimu  
`WMIC /OUTPUT:C:\ProcessList.txt path win32_process get Caption,Processid,Commandline` ... seznam procesů včetně všech argumentů přesměrovaný do souboru  
`wmic bios get serialnumber` ... sériové číslo počítače (WMI Console)  
`wmic cpu list`  
`wmic class win32_Processor get`  
`wmic product get name` ... seznam nainstalovaných programů  
`wmic product where name="sad das" call uninstall` ... odinstalace programu  
`wmic logicaldisk get caption,description,drivetype,providername,volumename` ... seznam logických disků  
`wmic diskdrive list brief /format:list` ... seznam fyzických disků  
`wmic os get lastbootuptime` ... uptime  
`wmic process where "name like '%chrome%'" get processid,parentprocessid,commandline` ... výpis celého příkazu u spuštěného procesu chrome, PID a rodičovského ID  
`winrm qc` ... (`qc` nebo `quickconfig`) – povolení Windows Remoting  
[`winrm get winrm/config`](https://blogs.technet.microsoft.com/askperf/2010/09/24/an-introduction-to-winrm-basics/) ... Ukáže konfiguraci Windows Remote Management  
`winrm enumerate winrm/config/listener` ... ukáže počet listenerů na WinRM  
[`winrs -r:http://vzdaleny_server "cmd"`](https://blog.thesysadmins.co.uk/winrm-winrs-and-forwarded-event-logs.html) ... remote shell – vzdálené spuštění shellu ([WinRM traces – logy](https://blogs.msdn.microsoft.com/wmi/2010/03/16/collecting-winrm-traces/))  
`xcopy /h *.* C:\temp` ... přesune všechny soubory včetně skrytých (/h) do C:\temp

## Výkon, performance

`perfmon` ... performance monitor – jako nmon na Unixu – umí ukládat statistiky výkonu  
[`perfview`](https://github.com/microsoft/perfview) ... získání informací o paměti a procesech, prohlížení tříd a výkonnostní analýza ([tutorial](https://channel9.msdn.com/Series/PerfView-Tutorial)  

## Ostatní příkazy

`DEVCON FIND =NET` ... najde síťové adaptéry  
`DEVCON disable @ROOT\NET\0000` ... zakáže první síťový adaptér  
`DEVCON enable @ROOT\NET\0000` ... povolí první síťový adaptér  
`fixmbr` ... opraví boot sektor (nahraje bootovací manažer windows) – lze z opravného média  
`winmsd /report c:\temp\collect-winmsd.txt` ... info o windows  

## Grafické programy – součásti Windows

`mmc.exe` ... Microsoft Management Console – spravování certifikátů, firewall, služby a jiných administratorských úkolů na tento i okolní počítače  

## Utility pro práci s WMI, registry atd

WMI – Windows Management Instrumentation – infrastruktura na spravování Windows.

[WMI Explorer](https://wmie.codeplex.com/) – průzkumník WMI objektů  
[Scriptomatic](https://technet.microsoft.com/en-us/scriptcenter/dd939957.aspx) – nástroj na generování WMI skriptů  

## Deployment Image Service and Management Tool (DISM)

Nástroj na provádění servisních operací na Windows, nebo offline obrazu v WIM formátu  

`Dism /online /Get-Drivers` ... seznam ovladačů v běžícím systému  
`Dism /online /Get-DriverInfo /driver:oem9.inf` ... info o ovladači  
`Dism /online /Get-Packages` ... seznam balíčků  
`Dism /online /Get-Features` ... seznam Features  
`Dism /online /Get-Intl` ... seznam nainstalovaných jazyků  

## Čištění Windows

`Dism.exe /Online /Cleanup-Image /AnalyzeComponentStore` ... analýza obsahu C:\Windows\WinSxS adresáře  
`schtasks.exe /Run /TN "\Microsoft\Windows\Servicing\StartComponentCleanup"` ... spuštění úkolu na čištění C:\Windows\WinSxS adresáře – smazání předchozích verzí komponent po 30 dnech  
`Dism.exe /online /Cleanup-Image /StartComponentCleanup` ... smazání předchozích verzí komponent (bez čekání 30 dnů)  
`Dism.exe /online /Cleanup-Image /StartComponentCleanup /ResetBase` ... smazání všech předchozích verzí všech komponent – nelze vrátit komponenty do předchozích verzí  
`Dism.exe /online /Cleanup-Image /SPSuperseded` ... smazání záloh před aplikací service packu  
[https://www.ghacks.net/2017/11/16/how-to-delete-downloaded-windows-update-files/](https://www.ghacks.net/2017/11/16/how-to-delete-downloaded-windows-update-files/) ... Čištění C:\Windows\SoftwareDistribution adresáře  

## Utility pro práci se soubory a disky

[Servant Salamander](http://www.altap.cz) – Souborový manažér ve stylu NC, VC, Windows Commanderu...  
[PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/) – SSH klient (šifrovaný telnet)  
[Pagent](http://www.chiark.greenend.org.uk/~sgtatham/putty/) – načtení klíčů pro automatickou autentifikaci klíčem  
[FTP Commander](http://www.internet-soft.com/ftpcomm.htm) – FTP klient ve stylu Norton Commanderu  
[WinSCP](http://winscp.sourceforge.net/eng/) – Další FTP program ve stylu Nortona, avšak tentokrát komunikuje přes SSH  
[7-zip](http://www.7-zip.org/) – komprimační manažér, umí pracovat s archívy 7z, bz2, gz, Tar, Zip, Arj, Cab, Rar, Tar, Rpm, Deb...  
[AlZip](http://www.altools.net/) – komprimační manažér – kromě spousty formátů podporuje Drag & Drop  
[Deepburner](http://www.deepburner.com/) – program pro vypalování CD/DVD. Vypaluje data, hudbu a obrazy (image) jiných CD a DVD. Uživatelsky přátelský.  
[Truecrypt](http://www.truecrypt.org/) – zakryptované datové kontejnery/disky  
[FreeOTFE](http://www.freeotfe.org/) – zakryptované datové kontejnery/disky  
guacamole – freeware web server na vzdálenou plochu  
`notepad++` ... vylepšený notepad  
Visual Studio Code ... Textový editor (IDE) ve stylu Sublime, Linux verze k dispozici  
<http://www.engelteddy.com/image-synchronizer/> ... synchronizace adresáře s FTP serverem  

## Programy pro práci s multimédii a internetem

[Firefox](http://www.czilla.cz/) – rychlý a propracovaný internetový prohlížeč s možností rozšíření  
[Thunderbird](http://www.czilla.cz/) – vynikající poštovní klient s možností rozšíření  
[XnView](http://perso.wanadoo.fr/pierre.g/) – prohlížeč a konvertor obrázků. Podporuje spoustu formátů, nestandardně rychlý, velmi přizpůsobivý, podpora slideshow.  
[WINAmp](http://www.winamp.com/) – přehrávač zvukových médií, který nabízí podporu mnoho zvukových souborů, skinovatelný  
[GIMP](http://www.gimp.org/) – Výborný grafický program ve stylu Photoshopu...  
[TightVNC](http://tightvnc.com/download.php) – sdílení obrazovky po síti  
`xming` ... program umožňující zobrazování X11 paketů z SSH (PuTTY)  
[RawCap](http://www.netresec.com/?page=RawCap) ... sniffer, umí i 127.0.0.1  

## Konfigurace

Logon/Logoff scripts – definovány v policies – Group Policy Management > User Configuration > Policies > Windows Settings > Scripts  
[Nastavení kultury – nová kultura](https://stackoverflow.com/questions/28281161/installing-more-cultures-on-windows-server-2012)  

## Prohlížení dokumentů

PS – [Ghost View](http://www.cs.wisc.edu/~ghost/) – prohlíží i PDF  
PDF – [Adobe Acrobat Reader](http://www.adobe.com)  
DVI – DVIWIN  

## Skriptovací a automatizační nástroje

[AutoIt](https://www.autoitscript.com/site/autoit/) ... automatizace klikání, Basic-like syntaxe  

## Windows příkazy

`system32\slmgr.vbs -skms server:port` ... nastavení KMS klienta – centrální management Windows licencí  
`system32\slmgr.vbs /ato` ... automatické spuštění služby?  
`netdom join $SERVER_NAME /domain:$DOMAIN /UserD:$USER /PasswordD:PASSWORD` ... přidá do domény  
`powershell -Command "Get-EventLog -LogName security"` ... spustí PowerShell a v něm uvedený příkaz v současném okně  

### Windows vestavěné programy

```txt
Accessibility Controls     access.cpl  
Add Hardware Wizard   hdwwiz.cpl
Add/Remove Programs   appwiz.cpl
Administrative Tools  control admintools
Automatic Updates   wuaucpl.cpl
Bluetooth Transfer Wizard   fsquirt
Calculator  calc
Certificate Manager   certmgr.msc
Character Map   charmap
Check Disk Utility  chkdsk
Clipboard Viewer  clipbrd
Command Prompt  cmd
Component Services  dcomcnfg
Computer Management   compmgmt.msc
Date and Time Properties  timedate.cpl
DDE Shares  ddeshare
Device Manager  devmgmt.msc
Direct X Control Panel (If Installed)*  directx.cpl
Direct X Troubleshooter   dxdiag
Disk Cleanup Utility  cleanmgr
Disk Defragment   dfrg.msc
Disk Management   diskmgmt.msc
Disk Partition Manager  diskpart
Display Properties  control desktop
Display Properties  desk.cpl
Display Properties (w/Appearance Tab Preselected)   control color
Dr. Watson System Troubleshooting Utility   drwtsn32
Driver Verifier Utility   verifier
Event Viewer  eventvwr.msc
File Signature Verification Tool  sigverif
Findfast  findfast.cpl
Folders Properties  control folders
Fonts   control fonts
Fonts Folder  fonts
Free Cell Card Game   freecell
Game Controllers  joy.cpl
Group Policy Editor (XP Prof)   gpedit.msc
Group Policy Result  gpresult.exe
Hearts Card Game  mshearts
Iexpress Wizard   iexpress
Indexing Service  ciadv.msc
Internet Properties   inetcpl.cpl
IP Configuration (Display Connection Configuration)   ipconfig /all
IP Configuration (Display DNS Cache Contents)   ipconfig /displaydns
IP Configuration (Delete DNS Cache Contents)  ipconfig /flushdns
IP Configuration (Release All Connections)  ipconfig /release
IP Configuration (Renew All Connections)  ipconfig /renew
IP Configuration (Refreshes DHCP & Re-Registers DNS)  ipconfig /registerdns
IP Configuration (Display DHCP Class ID)  ipconfig /showclassid
IP Configuration (Modifies DHCP Class ID)   ipconfig /setclassid
Java Control Panel (If Installed)   jpicpl32.cpl
Java Control Panel (If Installed)   javaws
Keyboard Properties   control keyboard
Local Security Settings   secpol.msc
Local Users and Groups  lusrmgr.msc
Microsoft Chat  winchat
Minesweeper Game  winmine
Mouse Properties  control mouse
Mouse Properties  main.cpl
Network Connections   control netconnections
Network Connections   ncpa.cpl
Network Setup Wizard  netsetup.cpl
Notepad   notepad
Nview Desktop Manager(If Installed)   nvtuicpl.cpl
Object Packager   packager
ODBC Data Source Administrator  odbccp32.cpl
On Screen Keyboard  osk
Opens AC3 Filter (If Installed)   ac3filter.cpl
Password Properties   password.cpl
Performance Monitor   perfmon.msc
Performance Monitor   perfmon
Phone and Modem Options   telephon.cpl
Power Configuration   powercfg.cpl
Printers and Faxes  control printers
Printers Folder   printers
Private Character Editor  eudcedit
Quicktime (If Installed)  QuickTime.cpl
Regional Settings   intl.cpl
Registry Editor   regedit
Registry Editor   regedit32
Removable Storage   ntmsmgr.msc
Removable Storage Operator Requests   ntmsoprq.msc
Resultant Set of Policy (XP Prof)   rsop.msc
Scanners and Cameras  sticpl.cpl
Scheduled Tasks   control schedtasks
Security Center   wscui.cpl
Services  services.msc
Shared Folders  fsmgmt.msc
Shuts Down Windows  shutdown
Sounds and Audio  mmsys.cpl
Spider Solitare Card Game   spider
SQL Client Configuration  cliconfg
System Configuration Editor   sysedit
System Configuration Utility  msconfig
System File Checker Utility (Scan Immediately)  sfc /scannow
System File Checker Utility (Scan Once At Next Boot)  sfc /scanonce
System File Checker Utility (Scan On Every Boot)  sfc /scanboot
System File Checker Utility (Return to Default Setting)   sfc /revert
System File Checker Utility (Purge File Cache)  sfc /purgecache
System File Checker Utility (Set Cache Size to size x)  sfc /cachesize=x
System Properties   sysdm.cpl
Task Manager  taskmgr
Telnet Client   telnet
User Account Management   nusrmgr.cpl
Utility Manager   utilman
Windows Firewall  firewall.cpl
Windows Magnifier   magnify
Windows Management Infrastructure   wmimgmt.msc
Windows System Security Tool  syskey
Windows Update Launches   wupdmgr
Wordpad   write
```

## Scénáře

### Spuštění jako správce

```shell
# spustit příkazový řádek s admin právy
PsExec.exe -s -i c:\Windows\System32\WindowsPowerShell\v1.0\powershell_ise.exe 
```

## Active Directory

[Microsoft Active Directory Topology Diagrammer](https://www.microsoft.com/en-us/download/confirmation.aspx?id=13380) ... vizualizace nastavení Active Directory  
`nslookup -type=srv _kerberos._tcp.YOUR-DOMAIN` ... získání Kerberos serveru na síti
