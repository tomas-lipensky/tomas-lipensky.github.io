---
title: LINUX - Ostatní příkazy
---

<http://www.ghacks.net/2009/08/02/manage-your-active-directory-from-linux-with-adtool/> ... spravování Active Directory z Linuxu  
`Nagios` ... monitoring  
<http://www.kegel.com/linux/pxe.html> ... network boot a vzdálená instalace  
`simple-scan` ... skenování  
`scanbuttond` ... démon, který monitoruje tlačítko skeneru a provádí akce  
`xte 'sleep 5' 'str ahoj' 'key Return'` ... pošle z klávesnice řetězec 'ahoj'. Součást balíčku xautomation  
`xte 'sleep 5' 'mousemove 9999 0'` ... posune myš na pozici (9999,0)  

## Prostředí - země, jazyk, kódování

`locale` ... vypíše nastavení prostředí  
`/etc/sysconfig/i18n` ... nastavení prostředí po startu  
`LC_ALL` ... proměnná nastavující prostředí  
`convmv -f iso-8859-1 -t utf8 -r --nosmart --notest .` ... zkonvertuje kódování souborů z iso1 do utf8  

## Soubory

`ar` ... informace o objektech knihoven  
`ldd` ... ukáže sdílené knihovny binárky  
`nm` ... symboly objektu  
`objdump` ... informace o objektech  
`strings` ... tisknutelné znaky ze souboru  
`ht` ... prohlížeč, editor a analyzátor ELF  
`elfsh` ... prohlížeč ELF  
`strace` ... trasuje binárku (systémové volání)  
`gdb` ... debugger  
`ltrace` ... trasuje volání knihovních funkcí  
`lsof` ... ukáže otevřené soubory a soubory, které proces využívá  
`ndisasm` ... disassembler  
`elfgrep` ... hledá knihovny v ELF souborech  
`file` ... rozpozná, co je to za soubor  
`sstrip` ... odstraní informace z hlavičky (balíček ELF Kickers) - ztíží analýzu ELF  
`fenris` ... další nástroje  
`nasm`  
`locate` ... vyhledává soubory pomocí indexu z updatedb  
`updatedb` ... prohledá všechny soubory na disku a zaindexuje je  
`hash` ... rychlé cesty k souborům - seznam použitých příkazů s absolutní cestou  
`` for i in *.html; do mv $i `basename $i .html`.shtml; done `` ... přejmenuje všechny soubory .html na .shtml  
`echo 30 > /proc/sys/vm/swappiness` ... nastaví ochotu swapovat na 30 ze 100, standardně je nastavena na 60/100  
Paragon NTFS <www.ntfs-linux.com> ... software umožňující čtení a zápis na disky NTFS  
`compress`  
`uuencode`  
`uudecode`  

### JSON

[jq](jq.html) - utilita na zpracování JSON souborů a manipulaci s objekty JSON  

## Různé

`look hello` ... podívá se ve slovníku (/usr/share/dict/words) na slova, která začínají řetězcem hello  
`watch -n 60 tail /etc/mtab` ... každých 60 sekund provede příkaz tail /etc/mtab  
`ldd PROGRAM` ... zjistí, jaké knihovny používá program PROGRAM  
`telinit 5` ... změní runlevel na 5  
`nice -n 20 find` ... spustí find se sníženou prioritou  
`clock` ... čas, který ukazuje BIOS  
`hwclock` ... čas, který ukazuje BIOS  
`/sbin/hwclock --systohc` ... podle systémového času nastaví čas v BIOSu  

## Bash

motd: zobrazuje „tipy dne“ při přihlášení ke konzoli  
`/etc/motd` ... soubor s tipy dne  

`set bell-style none` ... vypne pípání  
`$PS1` ... proměnná odpovídající za prompt  
barva: `"\e[Xm"` X - číslo barvy, X=0 výchozí  
barva + zvýraznění: `"\e[X;1m"`  
`man console_codes`  

### Příklad nastavení promptu

`shopt -s promptvars` ... zapíná interpretaci proměnných v $PS1  
`export PS1="[c:$?]$PWD> "` ... $? výstupní kód poslední procedury  
`export PS1="\e[34;1m[\u@\h]\e[0m[\t] \e[31;1m[\w]\n\e[32;1m\$ \e[0m"` ... víceřádkový prompt [user@host] čas ...  
`export TMOUT=240` ... odpojení po 4 minutách  

`for i in $(seq 1 8); do echo $i; done`  

## Počeštění

`export LC_ALL="cs_CZ"`  
(další proměnné: LC_COLLATE, LC_TIME, LC_MONETARY, LC_MEASUREMENT, LC_CTYPE, LC_NUMERIC, LC_MESSAGES, LC_PAPER, LC_NAME, LC_ADDRESS, LC_TELEPHONE, LC_IDENTIFICATION="en_US")  
`setxkbmap cz_qwerty`  

## [Počeštění na ROOTovi](http://www.root.cz/diskuse/592/71867/)

`cat /var/log/httpd/access_log` ... spojení Apache  
`cat /var/log/secure` ... důležitý log  
`tunelp` ... ladí tiskárny  
`chkconfig` ... práce se službami (--list, --add, --del, ...)  
`symlinks` ... kontroluje symbolické odkazy na disku  
`sfdisk -l -x | more` ... ukáže logické oddíly všech disků  
`loadkeys /usr/share/kbd/keymaps/i386/qwertz/de-latin1-nodeadkeys.map.gz` ... načtení překladové tabulky pro klávesy  

## SNMP

`snmpwalk -v2c -c OriRead 1.2.195.4` ... projde komunitu OriRead na serveru 1.2.195.4  
`snmpwalk -v2c -c OriRead 1.2.195.4 sss` ... ukáže metriky pro sss  

## Cloud

[rclone](http://rclone.org/drive/) ... nástroj CLI pro synchronizaci s cloudovými diskovými službami - Google Drive, Dropbox atd.  

## PS, PDF

`gswin32 -dNOPAUSE -sDEVICE=pdfwrite -sOUTPUTFILE=Merged.pdf -dBATCH 1.pdf 2.pdf 3.pdf` ... spojí PDF soubory do jednoho

## Konzole RSA

[OpenIPMI](http://openipmi.sourceforge.net/) ... otevřený projekt pro [IPMI](http://en.wikipedia.org/wiki/Intelligent_Platform_Management_Interface)  
[IBM Advanced Settings Utility (ASU)](http://www-947.ibm.com/support/entry/portal/docdisplay?brand=5000008&lndocid=MIGR-55021) ... nástroj pro konfiguraci karet RSA na IBM xSeries  

## Hry

[OpenArena](http://www.root.cz/clanky/openarena-arena-s-novymi-bojovniky/) - RPG střílečka  
[Warzone 2010](http://www.root.cz/clanky/warzone-2100-bitva-lidstva-proti-lidstvu/) - real-time strategie  
[Super TuxKart](http://www.root.cz/clanky/super-tuxkart-netradicni-zavody-motokar/) - arkáda  
[Neverball](http://www.root.cz/clanky/neverball/) - arkáda  
[Racer](http://www.root.cz/clanky/linuxove-hry-5-racer/) - simulátor  
[Flight Gear](http://www.root.cz/clanky/flightgear/) - simulátor  
[Vega Strike](http://www.root.cz/clanky/vega-strike/) - simulátor  
[VStrike](http://www.root.cz/clanky/vega-strike/) - simulátor  
[Search and Rescue](http://www.root.cz/clanky/search-and-rescue/) - simulátor
