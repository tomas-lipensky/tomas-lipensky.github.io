---
title: MP - Management Processor
---

Defaultní uživatel: `Admin`/`Admin`

## Základní `MP>` mód

`co` ... COnsole interface – konzole serveru, nebo nParu  
`vfp` ... Virtual Front Panel – monitoring stavu systému  
`cm` ... Command Menu – příkazová řádka MP  
`cl` ... Console Log viewer – prohlížení logu konzolí  
`sl` ... Show event Log viewer – prohlížení stavu hardwaru  
`fw` ... FirmWare update  
`he` ... HElp – nápověda  
`x` ... eXit  

## CO – konzole

`|B` ... návrat do MP menu  
`|E cf` ... aktivace klávesnice, pokud je více uživatelů v konzoli  
`vparstatus -w` ... číslo aktuálního vParu  
`|A` ... přepnutí do dalšího vParu  
`/opt/hpvm/bin/hpvmconsole -p myguest` ... VM MP – Virtual Machine Management Processor – přepínání mezi VM  

## VFP – přední panel

`|b` (nebo `q`) ... návrat do MP menu  

## CL – Console log

`|b` (nebo `q`) ... návrat do MP menu  
`?` ... nápověda ovládání  

## SL – Show event log

`|b` (nebo `q`) ... návrat do MP menu  

## HE – Help

`q` ... návrat do MP menu  

## CM – Command Menu

`|b` (nebo `ma`) ... návrat do MP menu  
`sysrev` ... ukáže všechny firmware  
`he` ... help – nápověda k příkazům  
`ls` ... lan status – ukáže síťové nastavení MP  
`lc` ... lan console – mění síťové nastavení  
`dns` ... konfigurace DNS nastavení  
`so` ... tvorba ssh/ssl klíčů a nastavení uživatelské bezpečnosti (logout timer, ...)  
`sa` ... System access – nastavování přístupu k MP (telnet, https, ...)  
`er` ... na starších MP – zapnout/vypnout vzdálený modem  
`el` ... na starších MP – zapnout/vypnout telnet  
`ew` ... na starších MP – zapnout/vypnout https  
`uc` ... user configuration – nastavení uživatelů  
`who` ... ukáže, kdo je zrovna připojený do MP  
`te` ... tell – napsat zprávu všem připojeným uživatelům  
`xd` ... restart MP (po změně síťového nastavení)  
`dc` ... default configuration – tovární nastavení  
`di` ... disconnect – odpojí všechny uživatele  
`rs` ... reset serveru  
`tc` ... (Transfer of Control) Crash dump + reset  
`pe` ... power entity – haltování jednotlivých nParů  
`pc` ... power control – zapínání/vypínání serveru  
`ps` ... power status – informace o chodu serveru a nParů  
