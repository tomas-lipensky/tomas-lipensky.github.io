---
title: vi
---

[Souhrn ovládání](http://lagmonster.org/docs/vi.html)  

[viemu](http://www.viemu.com/vi-vim-cheat-sheet.gif) ... cheatsheet s ovládáním vi  

## EDITACE

`Y`, `yy`, `:y`, `y$` ... aktuální řádek do schránky  
`y3l` ... 3 písmenka do schránky
`p` ... vložit ze schránky za  
`P` ... vložit ze schránky před  
`u` ... undo  
`ctrl-r` ... redo  
`D`, `dd` ... smazat celý řádek  
`d3d` ... smazat 3 řádky  
`J` ... spojit řádek s následujícím  
`x` ... smaže jeden znak dozadu  
`X` ... smaže 1 znak před kurzorem (backspace)  

## POHYBY V SOUBORU

`ctrl-b` ... page back  
`ctrl-f` ... page forward  
`ctrl-e` ... obrazovka o řádek nahoru  
`ctrl-y` ... obrazovka o řádek dolů  
`G` ... poslední řádek  
`gg` ... první řádek  
`H` ... na začátek stránky  
`M` ... na prostředek stránky  
`L` ... na konec stránky  
`(`, `)` ... věta vzad, věta vpřed  
`{`, `}` ... odstavec vzad, odstavec vpřed  
`%` ... skočit na přidruženou závorku (,),{,},[,]  
`|`, `0` ... začátek řádku  
`$` ... konec řádku  
`e` ... (end of word) konec slova (a-zA-Z)  
`E` ... (End of Word) konec slova (před mezerou)  
`b` ... (beginning of word) začátek slova (a-zA-Z)  
`B` ... (Beginning of Word) začátek slova (za mezerou)  
`w` ... (word) další slovo (a-zA-Z)  
`W` ... (Word) další slovo v širším smyslu (oddělené mezerou)  
`f:` ... posun na řádce na další výskyt znaku :  
`F:` ... posun na řádce na předchozí výskyt znaku :  
`h`, `j`, `k`, `l` ... znak: vlevo, dolů, nahoru, vpravo  
`ma` ... (marker) označení znaku označovačem a  
`'a` ... skočit na první slovo za označovačem a  
`` `a `` ... skočit na znak označený označovačem a  

## HLEDÁNÍ, NAHRAZOVÁNÍ

`/asdf` ... najde další výskyt asdf  
`?asdf` ... najde předchozí výskyt asdf  
`n` ... najde další výskyt naposledy hledaného řetězce  
`N` ... najde předchozí výskyt naposledy hledaného řetězce  
`:sROZSAH/CO/CÍM/PARAMETRY` ... nahrazení textu CO textem CÍM v rozsahu ROZSAH  
`ROZSAH` ... "1,3" – první až třetí řádek, ".,$" – aktuální řádek až poslední řádek, "%" – celý dokument  
CO  
`CÍM` ... "&" – text, který vyhovuje podmínce  
`PARAMETRY` ... "g" – všechny výskyty na řádku, "c" – potvrzení každé změny, "i" – ignoruje velikost písmen  

## Nastavení

`:set number/nonumber` ... zobrazují se čísla řádků nalevo od řádku  

## PŘÍKLADY

`:g/abc/ d` ... smazání všech řádků, na kterých je výraz "abc"  
`:1,$s/([a-z]\)\([A-Z]\)/\1\r\2/g` .. Mezi malým písmenem a velkým udělá nový řádek  

## Substituce

`:.,$s/a\{2,}/b/gi` ... nahradí 2 a více znaků A/a písmenem b  
`:%s/[^a]/a/g` ... nahradí libovolný znak kromě a znakem a  
`:%s/\(\w\+\)\(\s\)\(\w\+\)/\u\3\2\l\1\\r/` ... přehodí 1. a 2. slovo, první začne velkým písmenem, druhé malým, poté rozdělí řádek  
`:%s/a*1/&2/` ... za libovolný počet a-ček následovaných číslem 1 se přidá znak 2  

`.` ... any character except new line  
`\s` ... whitespace character  
`\S` ... non-whitespace character
`\d` ... digit  
`\D` ... non-digit
`\x` ... hex digit 
`\X` ... non-hex digit
`\o` ... octal digit  
`\O` ... non-octal digit
`\h` ... head of word character (a,b,c...z,A,B,C...Z and _)  
`\H` ... non-head of word character
`\p` ... printable character  
`\P` ... like \p, but excluding digits
`\w` ... word character 
`\W` ... non-word character
`\a` ... alphabetic character  
`\A` ... non-alphabetic character
`\l` ... lowercase character  
`\L` ... non-lowercase character
`\u` ... uppercase character  
`\U` ... non-uppercase character 

[Programování ve VI na ROOTovi](http://www.root.cz/clanky/editor-vim-a-programovani/)
