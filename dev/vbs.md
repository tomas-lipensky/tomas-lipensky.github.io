---
title: VBScript
---

## Externí odkazy

[Seznam příkazů a objektů](http://ss64.com/vb/)  
[Skriptování na MS](http://technet.microsoft.com/en-us/library/ee198844.aspx)  

## Spouštění VBScriptu

wscript a.vbs ... otevře VBScript v okně (neumožňuje výstup na stdout)  
cscript a.vbs ... otevře VBScript v konzoli  

## Proměnné a komentáře

dim aaa ... deklarace nové proměnné  
Const PI=3.14 ... definice konstanty  
Chr(56) ... znak o ascii kódu 53  
aaa = #1/1/2000# ... nastaví čas  
dim a(3) ... deklaruje 3 rozměrné pole  
dim aa() ... deklaruje pole  
dim b(3,3) ... deklaruje matici 3x3  
ReDim a(5) ... změní dimenzi pole a na 5  
A=Array(1, 2, 3) ... Nadefinuje 3 rozměrné pole o prvcích 1, 2, 3  
Join(A) ... Všechny prvky pole vsadí do jednoho řetězce, prvky oddělené mezerou  
Split("ahoj cau nazdar") ... rozdělí řetězec na pole  
Split("D:\aaa\bbb","\",2) ... rozdělí řetězec na pole, "\" oddělovač, maximálně na 2 pole  
Filter(pole, "Tomas", false) ... vrátí nové pole, které neobsahuje žádné prvky obsahující slovo Tomas  
UBound a ... vrátí velikost pole  
Set Args = Wscript.Arguments ... přiřazení objektu Wscript.Arguments proměnné (pole) Args (argumentů skriptu)  
Args(0) ... první parametr skriptu  
'komentář ... komentář pokud je první slovo na řádku i jinak  
Rem komentář ... komentář, pokud je první slovo na řádku, jinak :Rem  

## Podminky, cykly, vlastni funkce

If ? then ?  Else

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

Vysledek = FUNKCE (1, 2) ... volani funkce  
Exit Function ... predcasne ukonceni funkce

```basic
Sub PODPROGRAM (jedenParametr, druhyParametr)
  ?
End Sub
```

Call PODPROGRAM (1, 2) ... volani podprogramu  

### Funkce na promennych

String(0, "*") ... vystup je 60 hvezdicek  
UCase(aaa) ... prevede na velka pismena  
LCase("aHoJ") ... prevede na mala pismena  
a=StrComp("ahoj", "Aahoj") ... porovna retezce, 0 stejne  
Trim("  a  ") ... oseka mezery na zacatku a na konci (LTrim, RTrim zleva, zprava)  
Len("Ahoj") ... delka retezce  
Mid("a b v d", 3,1) výběre podretez začínájici na 3. pozici dlouhy 1 znak  
Right("Ahoj",2) ... Vybere prave 2 znaky retezce ("oj")  
Left("Ahoj",2) ... Vybere leve 2 znaky retezce ("Ah")  
Replace("Ahoj chlape", "Ahoj", "Nazdar") ... nahradi sekvence znaku v retezci jinymi  
Replace("ahoj chlape, aby ale.", "a", "A", 1, 2) ... nahradi 2 sekvence znaku v retezci jinymi, zacne na prvnim znaku (prvni 2 a nahradi na A)  
Instr("Ahoj Chlape", "Ch") ... Vrati pozici podretezce "Ch"  
Instr(5, "Ahoj Chlape", "ch", vsTextCompare) ... Vrati pozici podretezce "Ch" bez ohledu na velikost pismen. Zacina od 5 pozice  
Instr("aaa.jpg", ".jpg") ... Jako Instr, ale hleda od zadu  
Int(cislo) ... prevede promennou na cele cislo  
IsInt(a) ... vrati True pokud je a cislo  
IsStr, IsEmpty, IsDate, IsArray ... otestovani typu argumentu  
IsNumeric(cislo) ... vrati True, pokud je promenna cislo cislo  
FormatNumber(3,2) ... naformatuje cislo na tisk, ze obsahuje 2 desetinna cisla  
FormatPercent(1,2) ... naformatuje cislo na tisk, ze obsahuje 2 desetinna cisla a procenta (100,00 %)  
FormatCurrency(3,2) ... naformatuje cislo na tisk, ze obsahuje 2 desetinna a menu (3,00 Kc)  
FormatNumber(Now, vbGeneralDate) ... naformatuje cas na tisk, datum i cas (vbLongDate, vbShortDate, vbLongTime, vbShortTime)  
Rnd ... vrati nahodne cislo mezi 0 a 1  
Randomize ... vynuluje predchozi nahodne cislo  
`Fix(6 * Rnd) + 1` ... vrati nahodne cislo mezi 1 a 6  
Now ... aktuální datum a cas  
Date ... Aktualni datum  
Time ... Aktualni cas  
DateSerial(2012,20,40) ... Ukaze 20 mesicu a 40 dni od 1.1. 2012  
DateValue ... prevadi retezec na datum  
Hour ... Aktualni hodina
DateDiff ... rozdim mezi 2 datumy  
Round(5.7) ... zaokrouhli cislo (6)  
Sgn(-4) ... vrati znamenko  
Abs(-4) ... vrati absolutni hodnotu  
Sqr(2) ... vrati mocninu (4)  
Exp, Log, Sin, Cos ... Matematicke funkce  
CInt ... prevede vyraz na cislo  
CLng, CSng, CDbl, CCur, CStr, CBool, CByte, CDate ... prevede argument na urcity datovy typ  

## funkce obecne

Wscript.Echo "Ahoj" ... Vypise "Ahoj" na std vystup  
Document.Write "Ahoj" & jemnp & "!" ... tisk na "Ahoj" do aktuálního dokumentu (treba html)  
aaa=InputBox("Zadej cislo") ... vyskakovaci okno pro zadání vstupu  
MsgBox("Chyba uzivatele") ... vyskakovaci okno se zpravou  
AAA=MsgBox("Ano, ne?",vbYesNo) ... vykakovaci okno na Ano, ne (jine moznosti vbOKOnly, vbOKCancel, vbAbortRetryIgnore, vbYesNoCancel, vbRetryCancel, vbCritical, vbQuestion, vbExclamation, vbInformation)  
WScript.StdOut.Write("Enter Your full Name>") ... výpis na std. vystup  
WScript.StdIn.Read(0) ... cteni ze vstupu  
strMyName = WScript.StdIn.ReadLine() ... Prirazeni cteni ze vstupu  

## Objekty

Set Args=Wscript.Arguments ... Argumenty skriptu  
Set objShell=CreateObject("WScript.Shell") ... vytvoří novy objekt  
Set objCmdExec = objshell.exec("cmd /s dir C:") ... Na novem objektu spusti prikaz  
objCmdExec.StdOut.ReadAll ... vystup prikazu  
wscript.sleep 500 ... pocka 500 ms  
Set objFSO = CreateObject("Scripting.[FileSystemObject](http://ss64.com/vb/filesystemobject.html)") ... prace s File Systemy  
Set zip = objFSO.OpenTextFile(target, 2, vbtrue) ... otevre soubor pro zapis  
zip.Write "PK" & Chr(5) & Chr(6) & String( 18, Chr(0) ) ... zapise do souboru (hlavicku ZIPu)  
zip.Close ... uzavre soubor  
Set zip = nothing ... odstrani vazani promenne na objekt  
Set ObjSehll|[shell.application](http://msdn.microsoft.com/en-us/library/windows/desktop/bb774063%28v=vs.85%29.aspx)  

### Pouziti v HTML

&gt;SCRIPT LANGUAGE="VBSCRIPT"&lt; ... Zacatek VBScript bloku  
&gt;!-- ... VBScript blok musí být v kometari  
`window.open "http://google.com"` ... otevre URL google.com  
1.-&lt; ... konec komentare  
&gt;/SCRIPT&lt;  

&gt;SCRIPT LANGUAGE="VBSCRIPT"&lt; SRC="C:\VBS.vbs"&lt;&gt;/SCRIPT&lt; ... nacteni scriptu ze souboru
