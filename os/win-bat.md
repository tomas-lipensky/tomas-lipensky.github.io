---
title: Scripting - batch files
---

## Externí odkazy

[Seznam NT příkazů](http://ss64.com/nt/)  

## Příkazy

#### Proměnné, cykly, podmínky, výstupy

SET AAA=HELO  
ECHO %AAA%
`@echo %time%` ... vypíše aktuální čas  
`ECHO %OS%` ... vypíše verzi operačního systému  
`%USERNAME%` ... aktuální uživatel  
`%PATH%` ... cesta ke spustitelným souborům  
`%CD%` ... Current directory – aktuální adresář  

[IF](http://ss64.com/nt/if.html)  
`PRIKAZ1 && PRIKAZ2` ... jestli je příkaz 1 v pořádku, proveď příkaz 2  
[FOR](http://www.robvanderwoude.com/for.php) `%A IN (1 2) DO ECHO %A` ... použití FOR v příkazové řádce  
[FOR](http://www.robvanderwoude.com/for.php) `%%A IN (1 2) DO ECHO %%A` ... použití FOR v BAT souboru  

#### Ostatní příkazy

`ATTRIB` ... mění atributy souborů  
`ATTRIB +R +A +S -H D:\adresar\soubor` ... zapne atribut pro čtení, archiv a systémový soubor, vypne skrytý soubor  
`ATTRIB -R D:\ /S /D` ... vypne atribut jen pro čtení v aktuálním adresáři a jeho souborech (/S) i jeho podadresářích (/D)  
`CACLS` ... mění přístupová práva ACL k souborům a složkám  
`CACLS D: /T /G uzivatel:F` ... na disku D: a ve všech podadresářích dá uživateli plný přístup (G – Grant, F – Full access)  
`CACLS D:\adresar /E /R uzivatel` ... nenahradí práva, ale edituje je (/E). Odebere uživatele z ACL  
`CACLS D:\soubor /E /P uzivatel1:N uzivatel2:RWC /D uzivatel3` ... nahradí ACL pro uživatele 1 na None, uživatele 2 Read Write Change a zakáže uživatele 3 (Deny)  
`CALL D:\BATCH\SendSuccessMail.vbs` ... spustí VBS  
`cscript` ... jednotný příkaz na spouštění skriptů a kódu (perl, python, vbs), služby se musí registrovat  
`@echo OFF` ... vypne vypisování příkazů na obrazovku  
`md c:\users\<username>` ... založí adresář  
[net user](http://support.microsoft.com/kb/251394) klint >nul 2>&1 && echo User Exists || echo User doesn't exist  
`rmtshare \\SERVER\UZIVATEL$=c:\users\uzivatel /grant uzivatel:f /grant administrator:f /remove everyone` ... nasdílení adresáře v síti. Přístup mají jen uživatelé uzivatel a administrator (f – full, r – read, w – write, c – change), nikdo jiný  
`time /t` ... ukáže aktuální čas  
`type soubor.txt` ... vypíše obsah souboru  
`where` ... ukáže cestu ke spustitelnému programu, který je v aktuálním adresáři nebo v PATH  
`whoami` ... vypíše aktuálního uživatele včetně domény
