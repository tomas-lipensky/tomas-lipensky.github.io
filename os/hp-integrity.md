---
title: Integrity
---

## Integrity boot

### Boot proces na Integrity

- POST ... Power-On Self Test – test uložený v BootROM
- PAL ... Processor Abstraction Layer
- SAL ... System Abstraction Layer
- EFI boot manager/shell ... spouštěč firmware uložený v BootROM, který načítá informace o cestách k diskům z NVRAM
- EFI oddíl ... spouštěč systému, uložený v EFI systémovém oddílu – bootovací oblasti bootovacího disku. Ten načte soubor `auto`, který ukazuje na defaultní jádro a defaultní parametry
- `/stand/vmunix` ... jádro
- `init` ... init proces s nadefinovanými init levely a odpovídajícími procesy

### Struktura boot disku na Integrity – struktura na všech Xeon serverech stejná

- MBR ... Master Boot Sector
- GPT Partition Table ... tabulka Globally Unique IDentifier (GUID) – ukazatele na všechny EFI oddíly
- System Partition ... 1. EFI oddíl, obsahuje nahrávač kernelu a OS auto soubor: `\efi\hpux\hpux.efi`, `\efi\hpux\auto`, `\efi\hp\tools\network\ping.efi`, ...
- OS Partition ... 2. EFI oddíl, obsahuje LVM, nebo FS. LVM obsahuje PVRA, VGRA, BDRA, BBRA
- Service partition ... 3. oddíl – HPSV – HP Service partition, FAT32 oddíl, obsahující diagnostické a jiné nástroje
- GPT Partition Table ...

**[Manuální boot proces](http://www.intel/com/software/products/college/efishell/images/efi_shell_cmnd_1_1.pdf) – přerušení EFI stiskem klávesy Esc**  
[Seznam příkazů v EFI shellu](http://docstore.mik.ua/manuals/hp-ux/en/5991-1247B/ch04s13.html#aes-npar-287a)  
`help` ... nápověda  
`devices` ... vylistuje všechna bootovací zařízení  
`acpiconfig` ... ukáže ACPI konfiguraci  
`bcfg` ... nastavení bootovacího menu  
`map` ... ukáže všechna bootovací zařízení  
`fs2:` ... výběr zařízení fs, EFI oddíl 2, a vstup do něj  
`hpux` ... odstartuje `hpux.efi` startovací manažer  
`info` ... ukáže informace o systému  
`lanaddress` ... ukáže IP  
`lanboot` ... nastartuje systém ze sítě z Ignite serveru  
`exit` ... návrat do EFI boot manažeru  
`reset` ... restartuje server  

**ISL/IPL**  
`showautofile` ... ukáže obsah souboru `auto` (`\efi\hpux\auto`)  
`setauto "boot vmunix"` ... nastavení `\efi\hpux\auto`  
`boot vmunix` ... nastartuje jádro, jak je nadefinováno v `auto`  
`boot vmunix -is` ... nastartuje do single-user módu  
`boot vmunix -lq` ... nastartuje bez LVM quora  
`boot vmunix -lm` ... nastartuje do LVM údržbového módu  
`boot vmunix -lm` ... nastartuje do ladicího údržbového módu  
`boot vmunix.prev nproc=6000` ... nastartuje jádro v `/stand/vmunix.prev` s parametrem `nproc=6000`  
`ll` ... vylistuje seznam souborů v adresáři `/stand`  
`help -d` ... nápověda  
`exit` ... návrat do EFI menu  
`reset` ... reboot nParu  
