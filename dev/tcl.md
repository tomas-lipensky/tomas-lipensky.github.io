---
title: "[TCL](http://en.wikipedia.org/wiki/Tcl)/Jacl"
---

## Externí odkazy

[Jacl](http://publib.boulder.ibm.com/infocenter/wsdoc400/v6r0/index.jsp?topic=/com.ibm.websphere.iseries.doc/info/ae/ae/rxml_commandline.html) na IBM  
[další popis Jacl](http://utenti.multimania.it/yanorel6/2/ch55.htm)  

## Proměnné

`set a 5` ... nastaví proměnnou a  
`set b $a` ... nastaví proměnnou b podle proměnné a  

`unset a b` ... zruší definici proměnných a a b  
`info exist a` ... vrátí 0, pokud proměnná neexistuje, jinak 1  
`set len [string length RETEZEC]` ... přiřadí proměnné len délku řetězce RETEZEC  
`global len` ... nadefinuje proměnnou $len v proceduře z globálního prostředí – lze k ní přistupovat z procedury  

**Čísla**  
`expr $CISLO*4` ... provede výpočet  
`expr sqrt(5*$CISLO)` ... vypočítá druhé odmocniny z 5 × CISLO  
`incr a` ... zvětší hodnotu a o 1  

**Řetězce**  
`append "ahoj" vážený pane` ... přidá na konec skupiny písmen = ahojvaženýpane  
`string length $TEXT` ... délka řetězce $TEXT  
`string index "Ahoj" 2` ... vypíše znak na indexu 2 (o)  
`string range {Ahoj, jak se máš} 3 6` ... vypíše znaky od indexu 3 do indexu 6  
`string compare TEXT1 TEXT2` ... porovná TEXT1 a TEXT2. -1, pokud je TEXT1 lexikograficky menší, 1, pokud je větší  
`string match TEXT1 TEXT2` ... 1, pokud se texty shodují, jinak 0  
`string first "jak" "Ahoj jak se máš"` ... vrátí index 5 prvního výskytu podřetězce, jinak -1  
`string last "jak" "Ahoj jak jak se máš"` ... vrátí index 9 posledního výskytu podřetězce, jinak -1  
`string tolower AHOJ` ... převede text na malá písmena  

`string toupper ahoj` ... převede text na velká písmena  
`string wordend {Ahoj, jak se máš} 1` ... vrátí index posledního písmene slova, na které ukazuje index 1 (4)  
`string wordstart {Ahoj, jak se máš} 1` ... vrátí index prvního písmene slova, na které ukazuje index 1 (0)  
`string trim {Ahoj, jak se máš} ?Aash?` ... ořízne text na začátku a na konci o písmena Aash až po bílé znaky  
`string trimleft {Ahoj, jak se máš} ?Aash?` ... ořízne text na začátku o písmena Aash až po bílé znaky  
`string trimright {Ahoj, jak se máš} ?Aash?` ... ořízne text na konci o písmena Aash až po bílé znaky  
`regexp "jak s" {Ahoj, jak se máš}` ... najde regulární výraz v textu a vypíše 1, jinak 0  
**Seznamy** – speciální typy řetězců, jejichž prvky jsou oddělené bílým znakem  

`var SEZNAM [list a b c d]` ... vytvoření seznamu  
`lindex $TEXT 0` ... (List index) ukáže prvek/slovo na indexu 0  
`lindex $TEXT end` ... ukáže poslední slovo/prvek  
`llength $TEXT` ... (List length) ukáže počet slov/prvků  
`lrange $SEZNAM 2 4` ... vrátí 2. až 4. prvek seznamu  
`lappend SEZNAM e f` ... přidá do seznamu další prvky e a f – a b c d e f  
`linsert $SEZNAM 4 x y` ... vrátí seznam, do kterého přidá mezi 5. a 6. prvek prvky x a y  
`lreplace $SEZNAM 4 5 v w` ... vrátí seznam, ve kterém se 5. a 6. prvek nahradí prvky v a w  
`lsearch -exact $SEZNAM d` ... vrátí index prvku, který odpovídá zadání „d“  

`lsearch -regexp $SEZNAM ah` ... vrátí index prvku, který odpovídá regulárnímu výrazu „ah“  
`lsort -decreasing $SEZNAM` ... vrátí seznam seřazený od největšího po nejmenší  
`lsort -increasing $SEZNAM` ... vrátí seznam seřazený od nejmenšího po největší  
`concat $TEXT $SEZNAM` ... vrátí spojený seznam TEXT a SEZNAM  
`split {ahoj:pane} ?:o?` ... rozdělí text na prvky (prvky oddělené prázdným znakem – mezerou), oddělovací znaky jsou : a o  
`join {ahoj pane tomáši} :` ... spojí prvky seznamu znakem : místo mezery = ahoj:pane:tomáši  

**Pole** – seznam, jehož indexy jsou slova  

`set POLE1(prvek1) hodnota1` ... definuje pole POLE1 s indexem prvek1  
`array get POLE1` ... vypíše všechny prvky pole  
`array exists POLE1` ... vrátí 1, pokud proměnná existuje a je typu pole  
`array size POLE1` ... vrátí počet prvků v poli  
`array names POLE1` ... vrátí názvy indexů  
`array startsearch POLE1` ... zahájí prohledávání indexů pole POLE1 a vrátí ID prohledávání  
`array nextelement POLE1 s-1-POLE1` ... vrátí název dalšího indexu, pokud ještě nejsme na konci prohledávání  
`array anymore POLE1 s-1-POLE1` ... vrátí 1, pokud lze dále hledat, a 0, pokud už nejsou další indexy  
`array donesearch POLE1` ... ukončí prohledávání indexů pole POLE1 a zruší ID prohledávání  

## Podmínky

`if  boolean  then  body1  else  body2` ... podmínky  
`if ![info exists a] {set a 0} else {incr a}` ... podmínka – pokud neexistuje proměnná, definuje ji a přiřadí jí číslo nula. Jinak ji zvětší  
`switch  flags  value  {pat1  body1  pat2  body2  ...}` ... podmínka s výběrem  
`switch  -exact  --  $HODNOTA  { 1  { incr(A) } 2 { incr(A); incr(A) } default  { return A } }` ... příklad podmínky s výběrem  

## Cykly

`foreach HODNOTA SEZNAM commandBody`  

`foreach num {1 3 5 7 11 13} { puts $num }` ... vypíše všechna čísla  
`while  booleanExpr  body`  
`set i 0; while {$i < 5} { puts "i is $i"; incr i}` ... příklad  
`for initial test final body`  
`set numbers {1 3 5 7 11 13}; for {set i 0} {$i < [llength $numbers]} {incr i 1} { puts "i is $i" }` ... příklad cyklu for  

## Základní příkazy

`source c:/temp/script/SKRIPT.jacl` ... spustí externí skript  
`eval exec ls -l` ... spustí „ls -l“ z shellu  
`eval exec ls / > /tmp/aaa`  
`puts stdout {Ahoj - $text}` ... vypíše na obrazovku „Ahoj - $text“, neprovede se vyhodnocení  
`puts stdout "$text má [string length $text] znaků"` ... vypíše obsah proměnné text a počet znaků – vyhodnotí se výrazy  
`gets stdin AAA` ... načte do proměnné AAA řetězec ze standardního vstupu  
`lindex  $argv  0` ... první parametr z volání interpretu/skriptu  
`catch {expr 20 / 5} VYSLEDEK` ... přiřadí výsledek do proměnné VYSLEDEK a vrátí 0  
`catch {expr aaa / 5} VYSLEDEK` ... přiřadí chybu do proměnné VYSLEDEK a vrátí 1  

## Práce se soubory

`open /tmp/aaa w` ... otevře soubor pro zápis a vrátí FileID  
`puts FileID aaa` ... zapíše do souboru FileID  
`close FileID` ... zavře soubor FileID  
`open /tmp/aaa r` ... otevře soubor pro čtení a vrátí FileID  
`gets FileID` ... přečte řádek ze souboru FileID  
`close FileID` ... zavře soubor FileID  

## Procedury

Definice procedury

```tcl
proc podil {x y} {
set vysledek [expr $x/$y]
puts $vysledek
}
```

`podil 10 5` ... provede proceduru a předá jí argumenty 10 a 5  
`global len` ... nadefinuje proměnnou $len v proceduře z globálního prostředí – lze k ní přistupovat z procedury  

## Jacl v html

```html
<applet width=300 height=100 code=cornell.applet.Shell.class>
<param NAME="jacl.script" VALUE="buttons.tcl">
</applet>
```
