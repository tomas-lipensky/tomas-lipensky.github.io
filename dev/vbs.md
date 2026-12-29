---
title: VBScript
---

## Externí odkazy

[Seznam příkazů a objektů](http://ss64.com/vb/)  
[Skriptování na MS](http://technet.microsoft.com/en-us/library/ee198844.aspx)  

## Spouštění VBScriptu

`wscript a.vbs` ... otevře VBScript v okně (neumožňuje výstup na stdout)  
`cscript a.vbs` ... otevře VBScript v konzoli  

## Proměnné a komentáře

`dim aaa` ... deklarace nové proměnné  
`Const PI=3.14` ... definice konstanty  
`Chr(56)` ... znak o ASCII kódu 56 (8)  
`aaa = #1/1/2000#` ... nastaví čas  
`dim a(3)` ... deklaruje 3 rozměrné pole  
`dim aa()` ... deklaruje pole  
`dim b(3,3)` ... deklaruje matici 3x3  
`ReDim a(5)` ... změní dimenzi pole a na 5  
`A=Array(1, 2, 3)` ... nadefinuje 3rozměrné pole o prvcích 1, 2, 3  
`Join(A)` ... všechny prvky pole vsadí do jednoho řetězce, prvky oddělené mezerou  
`Split("ahoj čau nazdar")` ... rozdělí řetězec na pole  
`Split("D:\aaa\bbb","\",2)` ... rozdělí řetězec na pole, "\" oddělovač, maximálně na 2 pole  
`Filter(pole, "Tomas", false)` ... vrátí nové pole, které neobsahuje žádné prvky obsahující slovo Tomas  
`UBound a` ... vrátí velikost pole  
`Set Args = Wscript.Arguments` ... přiřazení objektu Wscript.Arguments proměnné (pole) Args (argumentů skriptu)  
`Args(0)` ... první parametr skriptu  
`'komentář` ... komentář pokud je první slovo na řádku i jinak  
`Rem komentář` ... komentář, pokud je první slovo na řádku, jinak :Rem  

## Podmínky, cykly, vlastní funkce

`If ? then ?  Else`

```basic
If (A>1 And B=True) Then
?
Else
?
End If
```

```basic
For I = 1 To 6
?
Next
```

```basic
do
?
Loop Until ?
```

```basic
do While ?
?
Loop
```

```basic
Select Case promenna
 Case "A"
  ?
 Case "B"
  ?
End Case
```

```basic
Function FUNKCE (jedenParametr, druhyParametr)
  ?
  FUNKCE=1
End Function
```

`Vysledek = FUNKCE (1, 2)` ... volání funkce  
`Exit Function` ... předčasné ukončení funkce

```basic
Sub PODPROGRAM (jedenParametr, druhyParametr)
  ?
End Sub
```

`Call PODPROGRAM (1, 2)` ... volání podprogramu  

### Funkce na proměnných

`String(0, "*")` ... výstup je 60 hvězdiček  
`UCase(aaa)` ... převede na velká písmena  
`LCase("aHoJ")` ... převede na malá písmena  
`a=StrComp("ahoj", "Aahoj")` ... porovná řetězce, 0 = stejné  
`Trim("  a  ")` ... oseká mezery na začátku a na konci (LTrim, RTrim zleva, zprava)  
`Len("Ahoj")` ... délka řetězce  
`Mid("a b v d", 3,1)` ... výběr podřetězce začínajícího na 3. pozici, dlouhého 1 znak  
`Right("Ahoj",2)` ... vybere pravé 2 znaky řetězce ("oj")  
`Left("Ahoj",2)` ... vybere levé 2 znaky řetězce ("Ah")  
`Replace("Ahoj chlape", "Ahoj", "Nazdar")` ... nahradí sekvence znaků v řetězci jinými  
`Replace("ahoj chlape, aby ale.", "a", "A", 1, 2)` ... nahradí 2 sekvence znaků v řetězci jinými, začne na prvním znaku (první 2 „a“ nahradí za „A“)  
`Instr("Ahoj Chlape", "Ch")` ... vrátí pozici podřetězce "Ch"  
`Instr(5, "Ahoj Chlape", "ch", vsTextCompare)` ... vrátí pozici podřetězce "ch" bez ohledu na velikost písmen. Začíná od 5. pozice  
`Instr("aaa.jpg", ".jpg")` ... jako Instr, ale hledá odzadu  
`Int(cislo)` ... převede proměnnou na celé číslo  
`IsInt(a)` ... vrátí True, pokud je a číslo  
`IsStr, IsEmpty, IsDate, IsArray` ... otestování typu argumentu  
`IsNumeric(cislo)` ... vrátí True, pokud je proměnná číslo  
`FormatNumber(3,2)` ... naformátuje číslo na tisk, aby obsahovalo 2 desetinná místa  
`FormatPercent(1,2)` ... naformátuje číslo na tisk, aby obsahovalo 2 desetinná místa a procenta (100,00 %)  
`FormatCurrency(3,2)` ... naformátuje číslo na tisk, aby obsahovalo 2 desetinná místa a měnu (3,00 Kč)  
`FormatNumber(Now, vbGeneralDate)` ... naformátuje čas na tisk, datum i čas (vbLongDate, vbShortDate, vbLongTime, vbShortTime)  
`Rnd` ... vrátí náhodné číslo mezi 0 a 1  
`Randomize` ... vynuluje předchozí náhodné číslo  
`Fix(6 * Rnd) + 1` ... vrátí náhodné číslo mezi 1 a 6  
`Now` ... aktuální datum a čas  
`Date` ... aktuální datum  
`Time` ... aktuální čas  
`DateSerial(2012,20,40)` ... ukáže 20 měsíců a 40 dní od 1. 1. 2012  
`DateValue` ... převádí řetězec na datum  
`Hour` ... aktuální hodina  
`DateDiff` ... rozdíl mezi 2 datumy  
`Round(5.7)` ... zaokrouhlí číslo (6)  
`Sgn(-4)` ... vrátí znaménko  
`Abs(-4)` ... vrátí absolutní hodnotu  
`Sqr(2)` ... vrátí druhou odmocninu  
`Exp, Log, Sin, Cos` ... matematické funkce  
`CInt` ... převede výraz na číslo  
`CLng, CSng, CDbl, CCur, CStr, CBool, CByte, CDate` ... převede argument na určitý datový typ  

## Funkce obecně

`Wscript.Echo "Ahoj"` ... vypíše "Ahoj" na standardní výstup  
`Document.Write "Ahoj" & jmeno & "!"` ... tisk "Ahoj" do aktuálního dokumentu (třeba HTML)  
`aaa=InputBox("Zadej cislo")` ... vyskakovací okno pro zadání vstupu  
`MsgBox("Chyba uzivatele")` ... vyskakovací okno se zprávou  
`AAA=MsgBox("Ano, ne?",vbYesNo)` ... vyskakovací okno s Ano/Ne (jiné možnosti vbOKOnly, vbOKCancel, vbAbortRetryIgnore, vbYesNoCancel, vbRetryCancel, vbCritical, vbQuestion, vbExclamation, vbInformation)  
`WScript.StdOut.Write("Enter Your full Name>")` ... výpis na standardní výstup  
`WScript.StdIn.Read(0)` ... čtení ze vstupu  
`strMyName = WScript.StdIn.ReadLine()` ... přiřazení čtení ze vstupu  

## Objekty

`Set Args=Wscript.Arguments` ... argumenty skriptu  
`Set objShell=CreateObject("WScript.Shell")` ... vytvoří nový objekt  
`Set objCmdExec = objshell.exec("cmd /s dir C:")` ... na novém objektu spustí příkaz  
`objCmdExec.StdOut.ReadAll` ... výstup příkazu  
`wscript.sleep 500` ... počká 500 ms  
`Set objFSO = CreateObject("Scripting.FileSystemObject")` ... práce se souborovými systémy, [FileSystemObject](http://ss64.com/vb/filesystemobject.html)  
`Set zip = objFSO.OpenTextFile(target, 2, vbtrue)` ... otevře soubor pro zápis  
`zip.Write "PK" & Chr(5) & Chr(6) & String( 18, Chr(0) )` ... zapíše do souboru (hlavičku ZIPu)  
`zip.Close` ... uzavře soubor  
`Set zip = nothing` ... odstraní vazbu proměnné na objekt  
`Set ObjShell = CreateObject("shell.application")` ... [shell.application](http://msdn.microsoft.com/en-us/library/windows/desktop/bb774063%28v=vs.85%29.aspx)  

### Použití v HTML

`<SCRIPT LANGUAGE="VBSCRIPT">` ... začátek VBScript bloku  
`<!--` ... VBScript blok musí být v komentáři  
`window.open "http://google.com"` ... otevře URL google.com  
`'-->` ... konec komentáře  
`</SCRIPT>`  

`<SCRIPT LANGUAGE="VBSCRIPT" SRC="C:\VBS.vbs"></SCRIPT>` ... načtení skriptu ze souboru
