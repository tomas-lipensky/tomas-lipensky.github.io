---
title: PowerShell
---

## Externí odkazy

[http://commandwindows.com](http://commandwindows.com/)  
[Pester - unit testy PowerShell skriptů](https://github.com/pester/Pester)  
[https://powershell.org/](https://powershell.org/) ... články, knihy, diskuze ohledně PowerShellu

## Programy spravovatelné PS

Exchange 2007+  
SQL 2008+  
System Center Data Protection  
System Center Operations Manager  
System Center Virtual Machine Manger  
atd.  

## Nápověda, debugging

`get-help` ... nápověda
`get-help get-member` ... nápověda k get-member
`get-member $aaa` ... popíše objekt $aaa, informace o objektu - třídy, hodnoty, vlastnosti
`get-command notepad` ... ukáže cestu k programu nebo plný název příkazu  

## Příkazy

`shell.set --enabled true` ... zapnutí Bash shellu
`& spustitelný_soubor parametr` ... spustí spustitelný soubor s parametry, které se neinterpretují jako PS parametry
`CALL D:\BATCH\SendSuccessMail.vbs` ... spustí VBS  

## Náhrady z shellu/bash

`příkaz | out-string -stream | select-string` ... příkaz | grep
`Get-ChildItem -Recurse *.* | Select-String -Pattern "ŘETĚZEC" | Select-Object -Unique Path` ... grep -irl "ŘETĚZEC" *
`get-childitem | select-string -Pattern "txt" -NotMatch` ... grep -v txt
`-ErrorAction SilentlyContinue` ... 2> /dev/null ... přepínač na potlačení chyb
`příkaz 2>$null >$null` ... náhrada 2>/dev/null >/dev/null
`příkaz | out-null` ... další náhrada >/dev/null
`Get-ChildItem -Path . -recurse | where { ($_.Mode -notlike 'd') -and ($_.LastWriteTime -gt (Get-Date).AddDays(-1)) }` ... find . -mtime -1
`Get-ChildItem -Path V:\Myfolder -Filter CopyForbuild.bat -Recurse` ... find -name CopyForbuild.bat
`get-childitem -filter "*.xls" | sort LastWriteTime` ... ls -ltr *.xls
`Invoke-WebRequest -uri "http:*www.google.com" -UseBasicParsing` ... curl http:*www.google.com, use basic parsing zabrání závislosti na Internet Exploreru
`$a | sort -unique` ... sort -u - case insensitive
`$a | select -uniq` ... sort -u, uniq - asi case sensitive
`$a | Get-Unique` ... sort -u, uniq - asi case sensitive
''gci . | %{$f=$_; gci -r $_.FullName | measure-object -property length -sum |
    select  @{Name="Name"; Expression={$f}}, @{Name="Sum (MB)"; Expression={"{0:N3}" -f ($_.sum / 1MB) }}, Sum } | sort Sum -desc |
  format-table -Property Name,"Sum (MB)", Sum -autosize'' ... du -smx *
`Get-PSDrive | Where Used -ge 0 | Select-Object Name,Used,Free` ... df - velikost a místo na disku  

## Proměnné

Proměnné jsou objekty, mohou obsahovat 1-dimenzionální proměnné, ale i sady proměnných
`help variables`  
`get-variable` ... seznam proměnných
`$p | get-member` ... všechny vlastnosti a třídy objektu – popis objektu
`$PSVersionTable` ... objekt obsahující hodnotu verze
`$profile` ... profilový powershell
`$a="$profile je profil"` ... vložení proměnné do proměnné
`$a="$profile je řetězec"` ... nezamění $profile za její hodnotu
`$text="Ahoj, moje číslo je {0:N0} je to {1:P2} procent" -f 50.5432 0.15555` ... formátování textu
`$d=Get-Date; "Dnes je {0: d. M. YYYY H:mm:ss}" -f $d` ... formátování data
`$a='1'; [int]$a` ... převede řetězec na celé číslo
`$?` ... true poslední příkaz bez chyby. False- poslední příkaz selhal
`[xml]$pes="&lt;dogs&gt;&lt;dog name="alik"/&gt;&lt;dog name="cvalik"/&gt;&lt;/dogs&gt;"`  
`$pes.dogs.dog[0]` ... ukáže vlastnost dogs, první prvek z pole
`$p[5..-1]` ... všechny prvky od 5tého do posledního
`$cells = @[^1]`  

`[^1]: (1,0,0,0),(0,0,0,0)` ... 2-dimenzionální pole – definice
`$cells.length`, `$cells.Count` ... velikost 2-dimenzionálního pole – řádky, sloupce
`$p[5..-1]` ... všechny prvky od 5tého do posledního
`$soubor | Get-Content C:\aaa.txt` ... načte všechny řádky do proměnné typu pole
`${C:\aaa.txt}=$soubor` ... uloží obsah proměnné do souboru
`$pole=@()` ... definice prázdného pole
`$pole=1,2,3,4,5` ... definice pole
`$asocpole=@{ "Ferda" = "mravenec"; "Pytlik"="brouk"}` ... definice asociativního pole
`$p[5..-1]` ... všechny prvky od 5tého do posledního
`$pole+=,6` ... přidání dalšího prvku do pole
`$asocpole = New-Object PSObject;` ... definice prázdného asociativního pole (hashtable), jiná možnost je @{}
`$asocpole=@{ "Ferda" = "mravenec"; "Pytlik"="brouk", 'beruška'=@{'tečky'=7}}` ... definice asociativního pole
`$asocpole.keys`, `$asocpole.values`, `$assocpole["Ferda"]`, `$assocpole[0]` ... seznam klíčů, seznam hodnot, hodnota pro klíč
`$asocpole.add( 'Bob', 'králík' )`, `$asspole.remove('Bo'")` ... přidání, odebrání prvku
`$null` ... prázdný objekt
`$error` ... pole chyb od startu powershellu
$multiline=@"text na
více řádků"@  
`$LASTEXITCODE`, `$?` ... poslední return code, True/False jestli poslední příkaz skončil dobře (bez chyb/výjimek)  
`$mycredentials = Get-Credential` ... interaktivní grafické okno na zadání kredencí (jméno, heslo)
`$password = [System.Web.Security.Membership]::GeneratePassword(16,3)` ... vygeneruje heslo
`$secpasswd = ConvertTo-SecureString "PlainTextPassword" -AsPlainText -Force` ... Vytvoří proměnnou tajný text ze zadaného textu
`$mycreds = New-Object System.Management.Automation.PSCredential ("username", $secpasswd)` ... vytvoří proměnnou typu credence
`[string]::IsNullOrEmpty($null)` ... vrátí $true když je parametr $null nebo prázdný  
`$person = new-object PSObject` ... nový prázdný objekt  
`[string]::IsNullOrEmpty($text)` ... vrátí true, pokud je text prázdný, nebo není definovaný  
`$aaa.contains('``n')` ... true kdyz retezec obsahuje novy radek  
`$person | add-member -type NoteProperty -Name First -Value $FirstName` ... přidá objektu podproměnnou  
`$person | Add-Member -NotePropertyName rodina -NotePropertyValue ([PSCustomObject]@{})` ... přidá podobjekt  
`($aaa.GetType()).Name` ... vrátí typ proměnné  

## Argumenty skriptu

`param([string]$soubor = "file", [string]$adresář = "directory")` ... převede -file a.txt do proměnné $soubor
`$MyInvocation.MyCommand.Name` ... jméno spuštěného skriptu právě jedoucího, něco jako v Bash basename $0
`$pid` ... číslo PID aktuálního procesu
`$MyInvocation.MyCommand.Path` ... celá cesta spuštěného skriptu (jaké $0 v bashi)  

## Konfigurace

`$profile` ... profily – skripty co se vykonají při startu PS
`C:\Windows\System32\WindowsPowerShell\v1.0\*ps1xml` ... výchozí vzhled zobrazení příkazu jako get-process atd. Neměnit, přestane fungovat. Je třeba vytvořit vlastní a podepsat  

## Operátory

`help operators`
`#`, `<# #>` ... komentáře
`>`, `>>`, `2>`, `2>>` ... přesměrování výstupu jako v shellu
`-and` `-or` `-not` `-xor` ... logické operátory
`-gt` `-lt` `-le` `-ge` `-eq` `-like` `-clike` ... binární operátory (když začíná na c – case sensitive, i – case insensitive)
`-cne` `-ne` ... case-sensitive not equal, not equal = nerovnosti
`+` `-` `*` `/` `%` ... aritmetické operátory
`()` ... operátorové závorky
`$p -is "array"` ... napíše, zda je proměnná pole
`"ahoj pane" -replace "pane","kluku"` ... substituce
`"ahoj" -replace '.{3}$','nebo'` ... nahradí poslední 3 znaky za 'nebo'
`"{1:f0}-{2:HH:MM}-{0}" -f "a", 4312.123412, $(get-date)` ... způsob, jak se [naformátuje](https://ss64.com/ps/syntax-f-operator.html) řádek
`(1..10) -join ";"` ... spojí prvky pole pomocí oddělovače, vrátí jako text
`"1,2,3" -split ","` ... vrátí pole, kde rozdělí text podle oddělovačů  
`Test-Path a.txt` ... vrátí True/False podle toho, jestli soubor/adresář existuje  

## Funkce

Funkce uložené v souboru psm1 (modul), mohou být naimportovány
`Function Pozdrav ($jmeno) { write-host "ahoj $jmeno"}` ... (možnost zadat typ `[string]$jmeno`) definice funkce s parametrem  
`pozdrav "Honzo"` ... (`pozdrav -jmeno Honzo`) vyvolání definované funkce  
`function secti ([int]$cislo1=0, [int]$cislo2= $(throw "nezadán parametr cislo2")) {}` ... výchozí hodnoty, druhá výchozí hodnota je "vykonej chybovou hlášku"  

## Řízení toku

`foreach-object ($i in $array) { Write-Host $i; $_ }` ... (`foreach`, `%`) pro každý prvek `$i` v poli `$array`, vypiš ho a vrať ho jako objekt  
`if ($promenna -eq $null) { "neni definovano" } elseif { "OK" } elseif { "nemuze nastat" }` ... if else podmínky  
`get-service | foreach` ... jiná možnost, jak udělat cyklus foreach  
`for ( $i=1 ; $i -lt 5 ; $i++ ) {}` ... for smyčka  
`while ( $i -ne 2 ) {}` ... while smyčka  
`break` ... přeruší cyklus  
`continue` ... přeskočí zbytek bloku a skočí zase na další běh bloku  
`& { write-out "ls" }` ... scriptblock – spustí kód v závorkách  

## Chyby, debugging

`-ErrorAction SilentlyContinue` ... potlačení chybových hlášení – akce jako $errorview, ale jen pro tento běh  
`-errorVariable x` ... chyba se uloží do proměnné $x pro tento běh příkazu i do $error  
`throw "chyba"` ... vyvolání výjimky/chyby a konec běhu skriptu  
`trap {"Error found: $_"}` ... zabránění ukončení programu, když nastane výjimka. Místo toho ji vypíše  
`write-error "chyba"` ... další způsob vyvolání výjimky/chyby, neukončí běh  
`$error` ... seznam všech chyb od startu PowerShellu  
`$errorview` ... přepínání různých vzhledů chyb  
[`$erroractionPreference`](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_preference_variables?view=powershell-6)`='SilentlyContinue'` ... výchozí akce, co má PS dělat, když narazí na chybu – pokračuje, nezobrazuje chybu, alternativy 'Stop' atd.  
`try { dir \asd } catch { write-host Error happen: $_.Exception.Message }` ... try a catch blok pro akce v případě chyby v try bloku  
`Set-PSDebug -Trace 1` ... zapne debug mód úrovně 1  
`Set-PSDebug -Step` ... ptá se mě, kdy chci skočím do interaktivního módu prohlížet proměnné, vrátím se exit-em  
`Set-PSDebug -off` ... vypnu debug mode  
`Set-StrictMode -version "1.0"` ... hlásí chyby, když proměnná neexistuje  
`Set-StrictMode -version "2.0"` ... hlásí chyby, i když proměnná neexistuje i když metoda, vlastnost neexistuje  
`Set-StrictMode -off` ... Vypne strict mode  
`$host.EnterNestedprompt()` ... skočí v tomto řádku do debug módu ve skriptu a po exit zase pokračuje  
`Set-PSBreakPoint -Command Stop-Process` ... definice break pointu pro příkazu Stop-Process (jiné užití: při změně proměnné, na řádku x), h help v interaktivním módu  
`Get-PSBreakPoint` ... vylistování break pointů  
`return` ... konec běhu smyčky (for, while, ..) nebo funkce  

## MSSQL

Import-Module SQLPS  
cd SQLSERVER:/  
cd SQL\ROCKET\DEFAULT\DATABASES\DATABASE\TABLES\Schema.Table\Columns  
Invoke-SqlCmd "CREATE TABLE Lide (id int, jmeno nvarchar(50), prijmeni nvarchar(50))"  
import-csv C:\labs\lide.csv | foreach { Invoke-sqlcmd ("INSERT INTO dbo.lide (id, jmeno, prijmeni) VALUES (" + $_.id + ", '" + $_.jmeno + "', '" + $_.prijmeni + "')") }  
Invoke-SqlCmd "SELECT TOP 10 * FROM lide"  

## proměnné

`$env:temp` ... proměnná prostředí (Get-help about_Environment_Variable)
`$args` ... argumenty (parametry) které doplňují příkaz, skript
`'banán'` ... řetězec
`('banán').GetType()` ... typ proměnné  

## Cmdlet-y

`add-content` ... totéž jako >>, podporuje parametr -encoding, přidá další obsah do souboru  
`add-windowsfeature / install-windowsfeature`  
[`Compare-Object $objekt1 $objekt2`](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/compare-object?view=powershell-6) ... (compare) porovná 2 objekty, ukáže rozdílnosti  
`Compare-Object $(Get-Content a.txt) $(Get-Content b.txt)` ... porovná 2 soubory  
`compress-archive -Path C:\co_zabalit -DestinationPath jmeno_archivu.zip` ... (PS5) komprese do zip balíčku  
`convertTo-html`  
`convertTo-csv`  
`Expand-Archive -Path jmeno_archivu.zip -DestinationPath C:\kam_rozbalit` ... rozbalení zip balíčku (PS5)
`export-clixml C:\a.xml` ... výstup objektu do XML  
`export-csv C:\a.csv` ... výstup objektu do CSV  
`format-disk`  
`format-table` ... zobrazí výstup jako tabulku (výchozí výstup)  
`FT id,processname -autosize` ... zobrazí výstup jako tabulku (FT = format-table), jen vybrané sloupce  
`format-list *` ... (fl) naformátuje výstup jako seznam "proměnná : hodnota", * zobrazí všechny hodnoty objektu (zobrazí to v jiné formě)  
`get-alias` ... vypíše nadefinované aliasy  
`get-command` ... seznam všech příkazů (aliasů, commandletů atd.)  
`get-childitem -recurse` ... (dir) rekurzivní seznam souborů  
`get-childitem | where { $_.Length -ge 10MB }` ... ukáže soubory větší než 10 MB  
`get-childitem HKCU:\,HKLM:\ -recurse -include *PowerShell*` ... rekurzivní hledání  
`Get-content soubor.txt` ... vypíše obsah souboru  
`Get-content soubor.txt -tail 20` ... vypíše posledních 20 řádků ze souboru  
`Get-Content [filename] | Select-Object -Last 10` ... PowerShell 2.0 a starší – tail ekvivalent  
`Get-Content server.log -wait` ... zobrazí a zobrazuje všechny nové řádky  
`get-executionpolicy (-list)` ... zobrazí nastavení pro spouštění PS skriptů  
`get-help *alias*` ... seznam všech příkazů obsahující "alias" v názvu  
`get-help help -full` ... kompletní info o příkazu help  
`get-help add-computer -examples` ... příklady  
`get-help -?` ... help  
`get-history` ... ukáže historii příkazů  
`get-itemProperty HKCU:\Software\Microsoft\Windows\CurrentVersion\Run "(Default)"` ... získá hodnotu registru  
`get-member` ... získá vlastnosti objektu (metody, vlastnosti, atd.)  
`get-process | where { $_.handles -gt 80 }`  
`get-psdrive` ... vylistuje všechny "PS disky" – aliasy pro různé objekty – disky, adresáře, registry, proměnné atd.
`Get-Random -Min 0 -Max 256` ... náhodné číslo 0 – 256  
`Get-Service | Where-Object {$_.displayName.StartsWith("NATION-")} | Select name` ... seznam všech služeb  
`get-wmiObject Win32_LogicalDisk|select DeviceID,@{Label='Free Space'; Expression={$_.FreeSpace/1GB}}` ... vylistuje logické disky  
`get-wmiObject Win32_OperatingSystem | fl $_.caption` ... vytiskne verzi operačního systému  
`group-Object Status` ... (group) seskupí položky z objektu podle sloupce Status  
`Invoke-History 85` ... vyvolá příkaz z historie  
`Invoke-Item C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe` ... spustí paralelně další PowerShell v jiném okně  
`Invoke-Expression ( Invoke-WebRequest "https://a.b/c.psi" )` ... (taky `IEX (IWR URL)`) ... stáhne skript a spustí ho  
`import-clixml` ... vypíše objekty z XML zachycené pomocí export-clixml  
`import-csv` ... importuje z CSV souboru  
`Install-WindowsFeature -name Web-Server -IncludeManagementTools` ... nainstaluje Windows feature Web Server  
`join-path ([Environment]::GetFolderPath("Desktop")) "text.txt"` ... spojí cesty  
`(Measure-Command {dir -include *.ps1 -recursive}).totalSeconds` ... měří kolik sekund trvá příkaz  
`measure-object -property sum -minimum -maximum sum` ... (measure) když se přesměrují objekty do measure, umí je změřit – počet objektů, min, max, avg, sum jednotlivých vlastností  
`new-item -path . -name new_dir -type directory` ... vytvoří nový adresář  
`new-item -path . -name new_file -type file -value "text"` ... vytvoří nový soubor  
`New-Item -Path $link -ItemType SymbolicLink -Value $target` ... (PS5) vytvoří symbolický odkaz  
`new-itemProperty`  
`out-gridview` ... zobrazí výstup v grafickém okně, filtr a třídění k dispozici  
`out-null` ... /dev/null  
`out-printer` ...  
`out-host` ... standardní výstup  
`out-file` ... výstup do souboru, nativní příkaz pro >  
`out-string -stream` ... vypíše objekty jako řetězec  
`Push-Location` ... uloží si aktuální adresář do paměti (stack)  
`Push-Location -stack job1` ... pojmenování stacku, možno mít více uložených  
`Pop-Location` ... vrátí aktuální adresář  
`read-host` ... vstup ze std. vstupu  
`remove-variable aaa` ... dealokuje proměnnou  
`remove-windowsfeature`  
`resolve-path` ... konvertuje relativní cestu na absolutní  
`restart-computer`  
`send-mailMessage` ... pošle e-mail  
`set-content` ... zápis do souboru, > má špatné kódování. Vytvoří nový soubor s obsahem z argumentu  
`Set-Content script.cmd '@echo ahoj' -Encoding ASCII` ... Zápis do souboru, musí se použít ASCII, výchozí kódování PS1 je UTF a skripty nejsou pak čitelné  
`set-executionpolicy remoteSigned` ... povolí spouštění PowerShell skriptů z lokální mašiny  
`Set-Service -Name sshd -StartupType Automatic` ... aktivace služby – automaticky se spustí po startu  
`select -property Name,VM -first 10` ... ukáže jen vlastnosti (parametry) Name a VM, jen 10 prvních řádků  
`select-object  -ExpandProperty Name` ... ukáže (expanduje) parametr Name  
`select-string "aaa"` ... jako grep  
`sort -property CPU -descending` ... seřadí výstup podle vlastnosti  
`split-path "C:\a.txt"` ... vrátí C:\, cestu k souboru, alternativa k dirname  
`split-path "C:\a.txt" -leaf` ... vrátí a.txt, jen jméno souboru bez cesty – alternativa k basename  
`start-process` ... (`start`) spustí soubor výchozí aplikací  
`start-process powershell` ... spustí PowerShell v novém okně  
`Start-Process -NoNewWindow pomaly_skript.ps1` ... pustí skript na pozadí aktuálního PS okna/skriptu  
`start-process "C:\Program Files (x86)\Microsoft Visual Studio\Installer\vswhere.exe" -ArgumentList "-v" -PassThru -Wait`  
`-NoNewWindow -Wait` ... spustí ve stejném okně, počká na konec programu  
`& "C:\Program Files (x86)\Microsoft Visual Studio\Installer\vswhere.exe"` ... spustí aplikaci, způsob, jak spustit program s cestou obsahující mezery  
`tee-object` ... uloží objekt do souboru, ale i na std. výstup  
[`where-object`](https://technet.microsoft.com/en-us/library/ee177028.aspx) `{ $_.name -eq "notepad" }` ... (where) vybere jen specifikované objekty, podobně jako v SQL  
`? name -eq notepad` ... jiný zápis `where { $_.name -eq notepad}`  
`write-host $profile -foregroundcolor red` ... vypíše na obrazovku proměnnou $profile červeně  
`` write-host "`n`n`thello`n" `` ... vypíše: nový řádek, nový řádek, tabulátor, hello, nový řádek  

## Podepisování klíčem

cd Cert:  
$cert=dir -recursive -CodeSigningCert | where { $_.thumbprint -eq "dsafasdfasdfsadf" }  
set-authenticodesignature -filepath  .\a.ps1 -certificate $cert  

## Uživatelé

`Get-WmiObject -Class Win32_UserAccount` ... seznam všech uživatelů  
`Get-WmiObject -class Win32_UserAccount -Filter 'LocalAccount=True' | Select-Object -first 1 -ExpandProperty SID` ... seznam lokálních uživatelů – jejich SID  
`Get-LocalGroupMember -name users` ... seznam lokálních uživatelů  
`([Security.Principal.SecurityIdentifier]'S-1-5-20').Translate([Security.Principal.NTAccount])` ... překlad SID S-1-5-20 na jméno uživatele  
`(New-Object System.Security.Principal.NTAccount("localadmin")).Translate([System.Security.Principal.SecurityIdentifier]).value` ... překlad uživatele na SID  
`Get-EventLog System -Source Microsoft-Windows-WinLogon` ... seznam přihlášení, odhlášení uživatelů, jako příkaz last v Linuxu  

## Práva k souborům

ACL - Access Control List se sklada z ACE - Access Control Entries - objekty typu Security.AccessControl.FileSystemAccessRule. Kazde ACE se sklada z 5 parametru: "Kdo - uzivatel, skupina, ..", "[Prava](https://docs.microsoft.com/en-us/dotnet/api/system.security.accesscontrol.filesystemrights?redirectedfrom=MSDN&view=netframework-4.7.2)", "dedicnost", "[propagacni pravidla](https://docs.microsoft.com/en-us/previous-versions/ms229747(v=vs.110)), "[zakaz, povoleni](https://docs.microsoft.com/en-us/dotnet/api/system.security.accesscontrol.accesscontroltype?redirectedfrom=MSDN&view=netframework-4.7.2)"

`get-acl C:/windows | fl *` ... naformátuje výstup tak, že ukáže všechna pole objektu  
`$acl=get-acl C:/windows/temp/a.txt` ... ukáže ACL, zkrácené info o souboru/adresáři  
`$accessRule=new-object System.Security.AccessControl.FileSystemAccessRule "Authenticated Users","Read","Allow"` ... vytvoření nového objektu – práva Read pro autentifikované uživatele  
`$acl.AddAccessRule($accessRule)` ... nového práva k existujícím právům  
`Set-Acl C:\Temp\a.txt $acl` ... nastavení práv souboru  
`New-Object Security.AccessControl.FileSystemAccessRule 'DOMAIN\user', 'ListDirectory, ReadAttributes, ...', 'ContainerInherit,  ObjectInherit', 'InheritOnly', 'Allow'` ... vytvoření pravidla (ACE) pro listování adresářů a čtení atributů  

## Práce s registry

`Set-Location HKCU:` ... přepne se do virtuálního souborového systému registru  
`Test-Path .\Software\hsg -ErrorAction silentlycontinue` ... zjistí, jestli existuje cesta v registrech  
`New-Item -Path HKLM:\Software -Name hsg` ... vytvoří novou registrovou složku  
`get-item -path "HKLM:\SYSTEM\CurrentControlSet\Services\chef-client"` ... ukáže registr  
`Get-ItemProperty -Path Registry::HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion` ... seznam proměnných daného registru  
`Set-ItemProperty HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\ EnableLUA 0` ... nastaví [LUA](https://docs.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-lua-settings-enablelua) na 0 (disabled) – zruší omezení práva uživatelů s administrátorskými právy  

## Certifikáty, klíče

`Get-ChildItem Cert:\ -recursive -CodeSigningCert | where { $_.thumbprint -eq "dsafasdfasdfsadf" }` ... nalezení certifikátu podle thumbprintu  
`set-authenticodesignature -filepath .\a.ps1 -certificate $cert` ... podepisování klíčem  
`Import-Certificate -FilePath cert.cer -CertStoreLocation LocalComputer\Root` ... import certifikátu do knihovny certifikátů  
`Import-PfxCertificate -Exportable -Password "aaa" -CertStoreLocation LocalComputer\My -FilePath cert.pfx` ... import klíče a soukromého klíče z klíčenky, povolí exportování  
Export-Certificate  
Export-PfxCertificate  
==Zjištění práv certifikátu==

```ps
$cert=Get-ChildItem CERT:\LocalMachine\My\88885BB00494362E50A3C206270C7053EADD6099 
$rsaFile = "C:\ProgramData\Microsoft\Crypto\RSA\MachineKeys\" + $cert.PrivateKey.CspKeyContainerInfo.UniqueKeyContainerName 
$acl=Get-Acl -Path $rsaFile 
$acl.Access 
```

==Přidání práv==

```ps
$permission="NT AUTHORITY\NETWORK SERVICE","Read","Allow" 
$accessRule=new-object System.Security.AccessControl.FileSystemAccessRule $permission 
$acl.AddAccessRule($accessRule) 
Set-Acl $rsaFile $acl 
$acl=Get-Acl -Path $rsaFile 
$acl.Access 
```

## Vzdálené spouštění

`$Host.ui.PromptForCredential("Matrix OS", "Enter the credentials","Administrator","")` ... nepovinné, změní texty v get-credential  
`$cred=get-credential` ... získá interaktivně kredence  
`$password=ConvertTo-Securestring -asPlainText -Force "Heslo"; $cred=New-Object System.Management.Automation.PSCredential("User", $password)` ... získá neinteraktivně kredence  
Invoke-Command -scriptblock { cls } -credential $cred -computername ROCKET  

## Síť, firewall, networking

`New-NetFirewallRule –DisplayName "Allow ICMPv4-In" –Protocol ICMPv4` ... povolí na firewallu ICMP ping  
New-NetFirewallRule -Name "WINRM-HTTPS-In-TCP" `  
  -DisplayName "Windows Remote Management (HTTPS-In)" `  
  -Description "Inbound rule for Windows Remote Management via WS-Management. [TCP 5986]" `  
  -Group "Windows Remote Management" `  
  -Program "System" `  
  -Protocol TCP `  
  -LocalPort "5986" `  
  -Action Allow `  
  -Profile Domain,Private ... nové pravidlo firewallu pro WinRM přes HTTPS  
`Disable-NetFirewallRule -Name "WINRM-HTTP-In-TCP-PUBLIC"` ... deaktivuje pravidlo FW  
`Get-NetIPConfiguration` ... síťové nastavení  
`Get-NetIPAddress` ... síťové adresy  
`Get-NetAdapter` ... seznam síťových adaptérů  
`Test-NetConnection -Port 53 -ComputerName 1.2.3.4` ... test síťového spojení (ping nebo jako netcat -z)  
`New-Object System.Net.Sockets.TcpClient("192.168.0.2", 80)` ... jako netcat -zv server port  
`Set-ItemProperty -Path HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters -Name IpEnableRouter -Value 1` ... zapne IP forwarding – vyžaduje restart  

## NUPKG – NuGet packages

`Get-Package` ... seznam nainstalovaných balíčků  
[`Find-Package`](https://docs.microsoft.com/en-us/powershell/module/packagemanagement/find-package?view=powershell-6) `.\aaa*` ... najde balíčky v aktuálním adresáři začínající na aaa  
`Find-Package .\aaa* |` [`Install-Package`](https://docs.microsoft.com/en-us/powershell/module/packagemanagement/find-package?view=powershell-5) ... nainstaluje balíčky, které nalezl Find-Package

## Moduly

`Get-module -listavailable` ... seznam všech nainstalovaných modulů, včetně starých verzí, včetně cest  
`Get-InstalledModule` ... seznam nainstalovaných modulů – poslední verze  
`Import-Module C:\labs\mod.psm1` ... Načtení modulu zadáním absolutní cesty  
`Import-module SQLPS` ... načte modul pro práci MS SQL server  
`Install-Module AAA -RequiredVersion 0.4` ... instalace konkrétní verze  
`Uninstall-Module AAA` ... odinstalace poslední verze modulu AAA  
`get-command -module SQLPS` ... ukáže příkazy modulu SQLPS  
`Register-PSRepository -Name FileShareRepo -SourceLocation '\\server1\FileShareRepo' -InstallationPolicy Trusted` ... přidání lokálního repozitáře modulů  
`Publish-Module -Name TestModule -Repository FileShareRepo` ... uloží modul do repozitáře  
`Get-PSRepository -Name FileShareRepo` ... informace o repozitáři  
`Find-Module -repository FileShareRepo` ... zobrazí balíčky v repozitáři  
`Unregister-PSRepository -Name FileShareRepo` ... odregistruje repozitář  

## Active Directory

Import-Module ActiveDirectory  

cd AD:\  
cd "DC=turbomax,dc=local"  
cd "CN=Users"  
`dir | where {$_.name -eq tomas} | select *,@{Label='Path';Expression={$_.PSPath}} | del` ... vymaže uživatele  
remove-ADUser tomas  
$secure=ConvertTo-SecureString "Password1" -asplaintext -force  
new-ADUser franta -AccountPassword $secure -Enabled $true  
`Invoke-SqlCmd -hostname . -Database AdventureWorks2012 -query "SELECT TOP 10 * from person.person" | foreach { New-ADUser -name ("user" + $_.id) -AccountPassword $password -Enabled $true -GivenName $_.FirstName -Surname $_.LastName }` ... vytvoření uživatelů z SQL tabulky  

`Get-ADGroup Skupina` ... (potřebuje RSAT) informace o AD skupině  
`Get-ADUser TLipensky` ... (potřebuje RSAT) informace o AD uživateli  
[`Get-ADDomain`](https://docs.microsoft.com/en-us/powershell/module/addsadministration/get-addomain) ... (potřebuje RSAT) informace o AD doméně  
`Add-Computer -DomainName #{new_resource.name} -Credential $mycreds -Force:$true -OUPath 'OU_INFO'` ... přidání do domény v PS  
## COM integrace – COM objekty

$object=New-Object -comObject WScript.Shell  
$object|Get-Member -memberType *Method  
$path=[system.environment]::getFolderPath('Desktop')  
$link=$wshell.CreateShortcut("$path\PowerShell.lnk")  
$link | get-member  
$link.TargetPath='powershell.exe'  
$link.Description='PS'  
$link.WorkingDirectory=$profile  
$link.IconLocation='powershell.exe'  
`$link.save()` ... uložení linku z objektu, pokud nenadefinujeme povinné parametry, tak bude chyba  

$IE=New-Object -ComObject 'InternetExplorer.Application'  
$ie.navigate("http://www.google.com")  
$ie.visible=$true  
$ie.quit  

$o=New-Object -ComObject Shell.Application  
`$o.ToggleDesktop()` ... minimalizace všech oken  

[threading.thread]::CurrentThread.CurrentCulture='en-US'  
$Excel=New-Object -Com Excel.Application  
$excel.visible=$true  
$excel.workbooks.add()  

## WMI

Informace poskytuje WMI služba (Windows Management Instrumentation)  
Get-WmiObject -list
Get-WmiObject Win32_OperatingSystem | fl *  
`Get-WmiObject Win32_Process | fl *` ... seznam procesů včetně plného příkazu  
`Get-WmiObject Win32_Process -Filter "name = 'notepad.exe'" | select CommandLine` ... filtr na notepad.exe a výpis plného příkazu  
Get-WmiObject Win32_NetworkAdapter | fl *  
Get-CimInstance CIM-Processor  
Get-CimInstance CIM-Processor -ComputerName .  
`Get-CimInstance Win32_Process -Filter "name = 'notepad.exe'" | select CommandLine` ... získá komplet informace o procesu, včetně příkazové řádky  
Get-WmiObject -class Win32_LogicalDisk  
Get-WmiObject -Query "Select * from Win32_LogicalDisk WHERE DeviceID='C:'"  

## Remoting

`Get-WinEvent -logName Security -ComputerName DC1 -credential startrek\administrator` ... jedna cesta jak spouštět příkazy

WinRM služba, jede na HTTP/HTTPS a SOAP, potřebuje PSv2, .NET2 a vyšší, ..., HTTP jede na portu 5985, HTTPS na portu 5986  
Elegantní cesta jak nastavit WinRM remoting (neomezený) : [https://gist.github.com/TechIsCool/d65017b8427cfa49d579a6d7b6e03c93](https://gist.github.com/TechIsCool/d65017b8427cfa49d579a6d7b6e03c93)  

`Enable-PSRemoting` ... spustí Set-WSManQuickConfig a různá pravidla na povolení  
`WinRM quickconfig` ... Win příkaz – nastaví listener, dovolí administrátorům přístup  
`Set-WSManQuickConfig` ... totéž, ale z PS  
`winrm get winrm/config/listener` ... zobrazení parametrů WinRM  
`Set-Item WSMan:localhost\Client\TrustedHosts -value * -Force` ... nastavení důvěry všem počítačům pro připojení WinRM  
`new-pssession` ... vytvoří nové připojení, ale nepřipojí se  
`enter-pssession` ... vytvoří a připojí se  
`$s=new-session|enter-session` ... připojí se k existujícímu spojení  
`get-pssession` ... seznam PS spojení  
`exit-pssession` ... vyskočí ze spojení  
`remove-pssession` ... ukončí spojení  
[`invoke-command`](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/invoke-command?view=powershell-6) `-computername aaa -Credential $cred -ScriptBlock {Get-Culture}` ... spustí příkaz na vzdáleném počítači pomocí WinRM  
`Invoke-Command -Session $s -ScriptBlock {Get-Culture}` ... spustí příkaz v otevřené session $s (pomocí new-session)  
## Jobs

`Start-Job -name NewJob -Scriptblock {Get-Service}` ... spustí úlohu na pozadí, např. na jiném počítači  
`Get-Job` ... informace o úlohách  
`Receive-Job -name newJob` ... obdrží výsledky – objekty z bufferu, může to být job ze scheduleru, výsledky se uloží na počítači v XML  
`Receive-Job -name newJob -keep` ... výsledky se nechají na počítači, nepřepíší se  
`Remove-Job -name newJob` ... smaže výsledky  
Get-SchedulerJob  
Set-SchedulerJob  
Set-ScheduledTask  
get-SchedulerTask  
`$akce = New-ScheduledTaskAction -Execute 'Powershell.exe' -Argument '-NoProfile -WindowStyle Hidden -command "& C:\script.ps1"'` ... nadefinuje akci  
`$spoustec = New-ScheduledTaskTrigger -Once -At 9am -User "System"` ... nadefinuje spouštěč: jednou, dnes v 9h, pod administrátorem  
`Register-ScheduledTask -Action $akce -Trigger $spoustec -TaskName "skript" -Description "Skript na údržbu disku"` ... vytvoří task  
`Start-ScheduledTask -TaskName "skript"` ... spustí job okamžitě nezávisle na čase ve spouštěči  
`Get-ScheduledTask -TaskName "skript" | Get-ScheduledTaskInfo` ... ukáže výsledek posledního běhu  
## Logování, auditování

[Start-Transcript](https://technet.microsoft.com/en-us/library/hh849687.aspx)  

## Regulární výrazy

`"cislo 00420 111 222 333" - match "\d{1-4}[ -]\n{1-3}[ ]?\n{1-3}[ ]?\n{1-3}"` ... zjistí přítomnost regulárního výrazu  
`$matches` ... výsledek hledání  
`$text -replace "(?m)^","> "` ... substituce na více řádcích, na začátek každého řádky vloží "> "  

## Práce s XML

`[xml]$xml="<a><b f='q'><c>text</c><d>3</d></b><b><c>nextext</c></b></a>"` ... import XML lze provést i zadáním řetězce  
`$xml2=[xml] (Get-Content c:\test.xml)` ... načtení XML ze souboru  
$xml.a.b.text="5"  
$xml.save("C:\employees.xml")  

## Eventlog

`Get-Eventlog -list` ... stará metoda, pomalá, ne všechny eventy, funguje všude
Get-EventLog Aplication | where { $_.EventType -eq "Error" }
Get-WinEvent -ListLog *operational*
[xml]$filter=Get-Content("xmlfilter.xml")

`($xml | Select-Xml -XPath /a/b)[0].Node` ... obsah prvního nodu /a/b[0]  
`Select-Xml -xml $xml -XPath //c | foreach { $_.node }` ... obsah všech nodů  
`Select-Xml -xml $xml -XPath "/a.b" | foreach { $_.node.InnerXml}` ... obsah všech <b>, včetně XML značek  
`(Select-Xml -xml $xml -XPath "//*[@f = 'q']").node.d` ... vyhledávám podle atributu  

## Práce s JSON

`$structure = get-content a.json | ConvertFrom-Json` ... převede JSON na paměťovou strukturu  
`$structure.neco.z.jasona = 35` ... změna struktury, ze které pak provedeme json  
ConvertTo-Json -InputObject $structure  

## Base64

`[Convert]::ToBase64String([System.Text.Encoding]::Unicode.GetBytes("Nazdarek"))` ... zakóduje text do Base64  
`[System.Text.Encoding]::Unicode.GetString([System.Convert]::FromBase64String('QQBoAG8AagA='))` ... rozkóduje text z Base64

`[^2]: "{0}:{1}" -f $username,$password)` ... nastavení hlavičky pro simple HTTP autentifikaci  
`Invoke-RestMethod -Headers @{Authorization=("Basic {0}" -f $base64AuthInfo)}` ... použití simple HTTP autentifikace  

$pwd = ConvertTo-SecureString "MyPassword" -AsPlainText -Force  
$cred = New-Object Management.Automation.PSCredential ('PsUser', $pwd)  
`Invoke-RestMethod 'http://httpbin.org/basic-auth/PsUser/MyPassword' -cred $cred` ... simple HTTP autentifikace  

`[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12` ... vynutí TLS 1.2 komunikaci  

## Eventlog (Windows události)

`Get-Eventlog -list` ... stará metoda, pomalá, ne všechny eventy, funguje všude  
Get-EventLog Application | where { $_.EventType -eq "Error" }  
`Get-EventLog Security -ComputerName $(hostname) -Source Microsoft-Windows-Security-Auditing | Where {$_.InstanceID -like "4624"}` ... seznam přihlášení do systému  
Get-WinEvent -ListLog *operational*  
[xml]$filter=Get-Content("xmlfilter.xml")  
Get-WinEvent -filterXml $filter  
`Get-WinEvent -ListLog * |Where-Object {$_.RecordCount}` ... seznam event log složek a počty eventů  

## Bitlocker

`Suspend-BitLocker` ... dočasně vypne protekci disku
`Enable-BitLocker` ... zašifruje disk
`Disable-BitLocker` ... zruší enkrypci disku
`Resume-BitLocker` ... obnoví enkrypci  

## Interaktivní příkazy

Get-Counter -listSet * | where { $_.CounterSetName -like "*processor*" }
get-Counter -Counter "\Processor(0)\% User Time" -Continuous | where { $_.CounterSamples.CookedValue -gt 10 } | foreach { "{0};{1}" -f (Get-date),($_.CounterSamples.CookedValue) }  

## Statistiky systému (metriky)

`get-counter` ... základní statistiky systému (CPU, paměť)  
Get-Counter -listSet * | where { $_.CounterSetName -like "*processor*" }  
get-Counter -Counter "\Processor(0)\% User Time" -Continuous | where { $_.CounterSamples.CookedValue -gt 10 } | foreach { "{0};{1}" -f (Get-date),($_.CounterSamples.CookedValue) }  
`get-counter -Counter "\.NET CLR Memory(*)\# Gen 0 Collections"` ... statistika paměti – Gen 0 collections  
`Get-Counter -ListSet * | Select-Object CounterSetName, Paths | Sort-Object CounterSetName` ... přehled všech kategorií a jednotlivých metrik  

## Disky, operace, enkrypce - BitLocker

`New-StoragePool -FriendlyName storagepool1 -StorageSubsystemFriendlyName "Windows Storage*" -PhysicalDisks (Get-PhysicalDisk -CanPool $true)` ... vytvoří pool disků  
`New-VirtualDisk -StoragePoolFriendlyName storagepool1 -FriendlyName virtualdisk1 -Size 2046GB -ResiliencySettingName Simple -ProvisioningType Fixed` ... vytvoří z poolu disků nový virtuální disk  
`Initialize-Disk -VirtualDisk (Get-VirtualDisk -FriendlyName virtualdisk1)` ... inicializuje nový disk  
`New-Partition -DiskNumber 4 -UseMaximumSize -DriveLetter Z` ... připojí nový disk jako disk Z:  
`Suspend-BitLocker C:` ... dočasně vypne ochranu disku  
`Resume-BitLocker C:` ... opět aktivuje ochranu disku  

## Sanpin-y

Stare moduly v PS v.1. V novych verzich je nahradily moduly, ale snapiny jsou furt podporovane

## Moduly

## .NET integrace

PowerShell is .NET aplikace (.NET alternativa Javy na Win platformach)

`$p=new-object System.Net.NetworkInformation.Ping` ... inicializace nového objektu dané třídy  
`$p.send` ... help k metodě  
`$a=$p.send('google.com')` ... vyvolání metody, návratový objekt se přiřadí proměnné `$a`  
`$a.Address.IPAddressToString` ... vypíše vlastnost objektu – IP adresu  
$message=New-Object System.Net.Mail.MailMessage(From,To)  
$message.Subject="Subject"  
$message.Body="Body"  
$attachment=New-Object System.Net.Mail.Attachment("c:\test.txt")  
$message.Attachments.Add($attachment)  
$client=New-Object System.Net.Mail.SmtpClient($SMTPServer)  
$client.Send($message)  
`[system.math]::PI` ... použití statické třídy (nelze vytvořit objekt) na získání konstanty pi  
`[Math] | get-member -static -membertype` ... získání vlastností a metod statické třídy  
`[System.Math]::Round(5432.4325)` ... zaokrouhlení čísla  
`[Environment]::GetFolderPath("Desktop")` ... vrátí cestu na Desktop  
[System.IO.Path]::Combine([Environment]::GetFolderPath("Desktop"),"test.txt")  
`[System.IO.Path] | gm -static` ... seznam statických metod a vlastností  
[`System.IO`](https://docs.microsoft.com/en-us/dotnet/api/system.io.path?view=netframework-4.5) ... práce se vstupy/výstupy  
`System.Text` ... práce s texty  
`System.Data` ... práce s databázemi  
System.Threading  
`System.Collections` ... práce s poli, asoc. poli atd.  
`System.Xml` ... práce s XML  
`System.Net` ... práce se sítí  
`System.Security` ... práce s bezpečností – enkrypce, dekrypce, certifikáty  
`System.Globalization` ... lokalizace  
$a=New-Object System.Globalization.Cultureinfo("cs-CZ")  
`$b=13.45; $b.toString("c")` ... přeformátuje to na měnu  
`$b.toString("c",$a)` ... přeformátuje to na český formát měny  
`$a.NumberFormat.CurrencySymbol="HUF"` ... změní měnu pro lokalizaci  
`[System.IO.Path]::GetRandomFileName()` ... náhodné jméno souboru  

`Add-Type -assembly "system.io.compression.filesystem"` ... načtení modulu  
`[io.compression.zipfile]::CreateFromDirectory($Source, "C:\a.zip")` ... komprese adresáře do zipu  
`[Reflection.Assembly]::LoadWithPartialName('System.IO.Compression.FileSystem')` ... práce s zipem  
`$z=[IO.Compression.ZipFile]::OpenRead("C:\a.zip"); $z.Entries; $z.Dispose()` ... ukáže obsah zip souboru  
`[System.IO.Compression.ZipArchive]$ZipFile = [System.IO.Compression.ZipFile]::Open('C:\a.zip', ([System.IO.Compression.ZipArchiveMode]::Update))` ... otevře soubor pro update  
`[System.IO.Compression.ZipFileExtensions]::CreateEntryFromFile($ZipFile, 'C:\a\soubor.txt', '\a\soubor.txt')` ... přidá soubor do archivu  
`$ZipFile.Dispose()` ... zavře archiv  

## Příklady

Get-Mailbox | Sort Size | Select -first 100 | Move-Mailbox Server2

### Test syntaxe powershell skriptu

```
$contents = Get-Content -Path skript.ps1 -ErrorAction Stop
$errors = $null
$null = [System.Management.Automation.PSParser]::Tokenize($contents, [ref]$errors)
```

#### Kultura a lokalizace

[Seznam lokalizací](https://docs.microsoft.com/en-us/windows-hardware/customize/mobile/mcsf/set-languages-and-locales)  
`Add-Type -AssemblyName "sysglobl"` ... potřebná knihovna
`[Reflection.Assembly]::LoadFile("$Env:SystemRoot\Microsoft.NET\Framework\v4.0.30319\sysglobl.dll")` ... potřebná knihovna – jiný způsob  
`[System.Globalization.CultureInfo]::GetCultures( [System.Globalization.CultureTypes]::AllCultures ) |where -Property Name -match 'vi'` ... zjištění nainstalovaných kultur pro Vietnam  
`$cbuilder = [System.Globalization.CultureAndRegionInfoBuilder]::CreateFromLdml( 'vi-VX' ); $cbuilder.Register();` ... registrace nové lokalizace  
`[System.Globalization.CultureAndRegionInfoBuilder]::Unregister( 'vi-VX' )` ... odinstalace/odregistrace lokalizace  
`$BaseCulture = [cultureinfo]::GetCultureInfo('vi-VN')` ... vyexportování kultury pro vi-VN  
`$BaseRegion = New-Object System.Globalization.RegionInfo 'VN'` ... vyexportování regionálního nastavení pro VN  
`$CultureBuilder = New-Object System.Globalization.CultureAndRegionInfoBuilder @('vi-VX',[System.Globalization.CultureAndRegionModifiers]::None)` ... vytvoření nového objektu správného typu  
`$CultureBuilder.LoadDataFromCultureInfo($BaseCulture)` ... naimportování kultury  
`$CultureBuilder.LoadDataFromRegionInfo($BaseRegion)` ... naimportování regionu  
`$CultureBuilder.save('C:\Windows\Temp\vi-VX.ldml')` ... uložení do LDML souboru  

## Powershell scripting - ps1

`Write-Host "Ahoj"` ... výstup na obrazovku – napíše Ahoj  
`write-output "aaa"` ... výstup do další roury, nebo na stdout  
`[console]::out.write("ahoj")` ... výstup na obrazovku bez nového řádku  
`[system.io.file]::WriteAllText("a.txt","ahoj")` ... výstup do souboru bez nového řádku  
`Get-Content a.txt` ... vypíše obsah souboru  
`Get-Content a.txt -totalcount 2` ... vypíše první 2 řádky souboru  
`Get-Content a.txt -last 2` ... vypíše poslední 2 řádky souboru

## Proměnné

`$aaa="Ahoj"` ... přiřazení proměnné  
`$heslo=$(Read-Host "Vloz heslo: ")` ... načte řetězec z klávesnice  
`$PSVersionTable.PSVersion` ... verze Powershellu  
`[System.Environment]::OSVersion.Version` ... verze Windows
`[Environment]::UserName` ... jméno uživatele  
`$env:username` ... to samé, jméno uživatele  
`$aaa="Deploy script"`  
`$ccc=$aaa.Split(" ")`  
`Write-Host $ccc[0]`  
`forEach ($line in (Get-Content a.txt) ) { $items=$line.split(","); Write-Host $items[0]; }` ... čtení souboru po řádku, jednoduchá implementace čtení CSV  
`$password=$(Read-Host -AsSecureString "Enter password: ")` ... načtení hesla jako secure string  
`$BSTR = [System.Runtime.InteropServices.Marshal]::SecureStringToBSTR($password)` ... převod secure string na plain text  
`$PlainPassword = [System.Runtime.InteropServices.Marshal]::PtrToStringAuto($BSTR)` ... převod secure string na plain text – druhá část  

```ps1
$directory=$( Read-Host "Enter directory with dsx files: ")
  $files = Get-ChildItem $directory
  for ($i=0; $i -lt $files.count; $i++) {
    $filename=$files[$i].FullName
    Write-Host $filename
    if ( $filename -like "*ps1") { Write-Host is powershell }
    if ( $filename -contains "*exe") { Invoke-Expression "date" }
  }
  Invoke-Expression "date"
```

## Scenare

### Preposilani paketu - rerouting

`Install-WindowsFeature RemoteAccess -IncludeManagementTools`  
`Install-WindowsFeature -Name Routing -IncludeManagementTools -IncludeAllSubFeature`  
`Install-WindowsFeature -Name "RSAT-RemoteAccess-Powershell"`  
`Install-RemoteAccess -VpnType RoutingOnly`  
`Get-NetAdapter | Set-NetIPInterface -Forwarding Enabled`
