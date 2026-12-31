---
title: AIX - Tisk
---

## [lpd](http://www.ahinc.com/aix/printer.htm)

### Start

`startsrc -s lpd`

### Stop

`stopsrc -s lpd`

### Status

`lssrc -s lpd`  
`/usr/lib/lpd/pio/etc/piolsvp -p` ... výpis všech tiskáren včetně ovladače  
`/usr/bin/lsallq` ... výpis všech tiskových front  

### Konfigurace

`smitty print` ... práce s tiskárnami  
`/usr/lib/lpd/pio/etc/piomkjetd mkpq_jetdirect -p 'generic' -D asc -q 'nlp103' -h 'nlp103' -x '9100'` ... vytvoří tiskovou frontu `nlp103` s portem 9100  
`/usr/lib/lpd/pio/etc/piomkjetd mkpq_jetdirect -p 'generic' -D pcl -q 'PW-HPLJ8000' -h '161.120.232.252' -x '9100'`  
`lsvirprt -qQUEUE -dhp@QUEUE -a _Z` ... ukáže parametr `_Z` tiskárny `QUEUE`  
`/usr/sbin/piomisc_base two_devices rmpq 'PW-HPLJ8000'` ... smaže tiskovou frontu  
`/usr/sbin/chvirprt -q PW-HPLJ8000 'hp@'PW-HPLJ8000 -a _d=p`  
`chvirprt -qnlp103 -dhp@nlp103 -a _Z=!` ... změní parametr `_Z` tiskárny `nlp103`  
`switch.prt -d` ... ukáže typ tisku (BSD, SystemV)  
`switch.prt -s SystemV` ... změní typ tisku na SystemV  

### Konfigurační soubory

`/var/spool/lpd/pio/@local/custom/*` ... definice všech parametrů tiskáren  
`/etc/qconfig` ... konfigurační soubor tiskáren  
`/etc/bootptab` ... definice boot/ptab  

### Tiskové fronty

`qchk -Pskp044` ... vypíše tiskovou frontu tiskárny `skp044`  
`lpstat -pskp044` ... vypíše tiskovou frontu tiskárny `skp044`  
`enq -L` ... dlouhý status výchozí fronty  
`enq -q -P LP0` ... výpis fronty `LP0`  
`enq -A` ... status všech tiskových front  
`/var/spool/lpd/stat` ... každá úloha zde má soubor se statusem  
`/var/spool/qdaemon` ... každá úloha zde má tisková data  
`/var/spool/lpd` ... každá úloha zde má informace o tisku, odkaz na tisková data atd.  

`qprt -Pprinter /etc/motd` ... pošle soubor `/etc/motd` do tiskové fronty „printer“  
`lpr -P printer /etc/motd` ... pošle soubor `/etc/motd` do tiskové fronty „printer“  

`cancel 940` ... zruší tiskovou úlohu 940  
`qcan -x 940 -P abu1_1` ... zruší úlohu 940 v tiskové frontě `abu1_1`  
`lprm -P abu1_1 940` ... zruší úlohu 940 v tiskové frontě `abu1_1`  

`/usr/bin/enq -U -P HPLJ8000` ... připojí tiskovou frontu `PW-HPLJ8000` k tiskárně  
`/usr/bin/enq -D -P HPLJ8000` ... odpojí tiskovou frontu `PW-HPLJ8000` od tiskárny (po dokončení tisku)  
`enq -K -P HPLJ8000` ... odpojí tiskovou frontu `PW-HPLJ8000` od tiskárny (zruší aktuální tiskovou úlohu)  
`enq -q -P HPLJ8000` ... ukáže status tiskové fronty  
`enq -Q lp0 -#318` ... přesune tiskovou úlohu 318 do fronty `lp0`  
`enq -h -P hp1111` ... všechny úlohy ve frontě `hp1111` změní status na hold (zastavit tisk)  
`enq -p -u fred` ... tiskové úlohy uživatele `fred` přepne do stavu release – opětovný tisk  
`enq -X -P hp1111` ... zruší všechny úlohy ve frontě `hp1111`  
`disable HPLJ8000` ... zastaví tisk ve frontě `HPLJ8000`  
`enable HPLJ8000` ... spustí tisk ve frontě `HPLJ8000`  
`accept HPLJ8000` ... umožní přijímání úloh ve frontě `HPLJ8000`  
`reject HPLJ8000` ... zakáže přijímání úloh ve frontě `HPLJ8000`  
`qadm` ... frontend pro `enq`  
`qadm -Q` ... zastaví tiskový systém  
`qadm -D FRONTA` ... zastaví posílání úloh na tiskárnu  
`qadm -U FRONTA` ... povolí odesílání úloh na tiskárnu. Dokončí aktuální úlohu  
`qadm -K FRONTA` ... povolí odesílání úloh na tiskárnu. Zruší aktuální úlohu  
`qadm -X FRONTA` ... zruší všechny úlohy ve frontě  
`qpri -# 123 -a 18` ... změní prioritu úlohy 123 na 18  
