---
title: PA-RISC
---

## PA-RISC boot

### Boot proces na PA-RISC

- POST ... Power-On Self Test – test uložený v BootROM
- PDC ... Processor Dependent Code – test uložený v BootROM
- IODC ... I/O Dependent Code – test uložený v BootROM
- PDC/BCD ... Boot Console Header – spouštěč firmware uložený v BootROM, který načítá informace o cestách k diskům z NVRAM
- ISL/IPL ... Initial System/Program Loader – spouštěč systému, uložený v LIF (Logical Interchange Format) oblasti bootovacího disku. Ten načte soubor `AUTO`, který ukazuje na defaultní jádro a defaultní parametry
- `/stand/vmunix` ... jádro
- `init` ... init proces s nadefinovanými init levely a odpovídajícími procesy

### Struktura boot disku na PA-RISC

- LIF Header
- PVRA ... Physical Volume Reserved Area – informace o PV
- BDRA ... Boot Data Reserved Area – ukazatele na `/stand`, swap a `/`
- LIF Area ... obsahuje ISL/IPL, `AUTO` a jiné nástroje potřebné na lokalizaci jádra a jeho spuštění
- VGRA ... Volume Group Reserved Area – informace o struktuře VG
- LVs ... logické oddíly
- volné místo
- BBRA ... Bad Blocks Reserved Area – místo na ukládání dat místo poškozených sektorů na disku

Boot disky bez LVM mají místo VGRA, LVs a volného místa jeden HFS oddíl a na konci disku místo pro swap  

### Manuální boot proces – přerušení BCH stiskem klávesy Esc

`help` ... nápověda  
`in all` ... ukáže informace o systému  
`search` ... vylistuje všechna bootovací zařízení  
`search ipl` ... vylistuje všechna bootovací zařízení obsahující IPL  
`path` ... ukáže, které cesty jsou nastavené jako `pri`, `haa`, `alt`  
`path pri x/x.x.x` ... nastaví cestu `x/x.x.x` jako primární (1.) cestu v NVRAM  
`path haa x/x.x.x` ... nastaví cestu `x/x.x.x` jako HA alternativní (2.) cestu v NVRAM  
`path alt x/x.x.x` ... nastaví cestu `x/x.x.x` jako alternativní (3.) cestu v NVRAM  
`boot pri` ... nastartuje systém z disku v primární cestě  
`boot haa` ... nastartuje systém z disku v HA alternativní cestě  
`boot alt` ... nastartuje systém z disku v alternativní cestě  
`boot x/x.x.x` ... nastartuje systém z disku v zadané cestě  
`boot lan.x.x.x.x install` ... nastartuje systém ze sítě z Ignite serveru na IP adrese `x.x.x.x`  
`auto` ... ukáže parametry autobootu  
`info` ... ukáže informace o serveru?  
`lan_addr` ... ukáže IP  
`date` ... datum a čas  
`reset` ... restartuje server  

### ISL/IPL

`hpux` ... nastartuje jádro, jak je nadefinováno v HP-UX  
`hpux ls` ... vylistuje seznam souborů v adresáři `/stand`  
`hpux show autofile` ... ukáže obsah souboru `AUTO`  
`hpux -is` ... nastartuje do single-user módu  
`hpux -lq` ... nastartuje bez LVM quora  
`hpux -lm` ... nastartuje do LVM údržbového módu  
`hpux /stand/vmunix.prev nproc=6000` ... nastartuje jádro v `/stand/vmunix.prev` s parametrem `nproc=6000`  
