---
title: Perl - Regularní výrazy
---

## Akce s regulárními znaky

`$RETEZEC =~ s/TEXT1/TEXT2/;` ... zamění první výskyt TEXT1 na řádku textem TEXT2  
`$RETEZEC =~ s/TEXT1/TEXT2/g;` ... zamění každý výskyt TEXT1 na řádku textem TEXT2  
`$RETEZEC =~ s/TEXT1/TEXT2/gi;` ... zamění každý výskyt text1 (nerozlišuje velká/malá písmena) na řádku textem TEXT2  
`if( m/TEXT/ )` ... Vyhledávání pomocí regulárních znaků  

## Metaznaky

`^` ... začátek řetězce  
`$` ... konec řetězce  
`.` ... libovolný znak kromě nového řádku  
`a*` ... výskyt znaku a 0krát nebo vícekrát  
`+` ... výskyt znaku a 1krát nebo vícekrát  
`?` ... výskyt 0krát nebo 1krát; nebo: nejkratší shoda  
`a?` ... nula nebo jedno a (tj. nepovinné a)  
`repetition?` ... totéž co opakování, ale bere se nejkratší shoda  
`|` ... alternativa  
`( )` ... seskupení; uložení do paměti  
`[ ]` ... množina znaků  
`[abc]` ... libovolný ze znaků: abc  
`[0-9]` ... libovolný znak od 0 do 9 podle ASCII tabulky  
`[\-]` ... znak pomlčka  
`[\n]` ... znak nový řádek  
`[^abc]` ... cokoliv kromě znaků abc  
`a{3}` ... znak a 3× po sobě  
`a{2,}` ... znak a alespoň 2× po sobě  
`a{2,3}` ... znak a 2× až 3×  
`\` ... zrušení speciálního významu znaku, nebo začátek speciální sekvence  

## Speciální lomítkové znaky

`\t` ... tabulátor  
`\n` ... nový řádek  
`\r` ... návrat na začátek řádku (CR)  
`\xhh` ... znak podle šestnáctkového kódu hh  
`\b` ... hranice slova  
`\B` ... není hranice slova  
`\w` ... slovní znak - ekvivalent `[a-zA-Z_]`  
`\W` ... ne slovní znak  
`\s` ... prázdný znak (mezera, tabulátor, nový řádek)  
`\S` ... znak, jenž není prázdný znak  
`\d` ... číselný znak - ekvivalent `[0-9]`  
`\D` ... nečíselný znak  

### Příklady regulárních znaků

`abc` ... abc (přesně tato posloupnost znaků, ale kdekoliv v řetězci)  
`^abc` ... abc na začátku řetězce  
`abc$` ... abc na konci řetězce  
`a|b` ... a nebo b  
`^abc|abc$` ... řetězec abc na začátku nebo na konci řetězce  
`ab{2,4}c` ... a následované dvěma, třemi nebo čtyřmi b a poté c  
`ab{2,}c` ... a následované alespoň dvěma b a poté c  
`ab*c` ... a následované libovolným počtem (nula a více) b a poté c  
`ab+c` ... a následované jedním nebo více b a poté c  
`ab?c` ... a následované nepovinným b a poté c; tedy abc nebo ac  
`a.c` ... a následované jedním libovolným znakem (kromě nového řádku) a poté c  
`a\.c` ... přesně a.c  
`[abc]` ... jeden ze znaků a, b nebo c  
`[Aa]bc` ... Abc nebo abc  
`[abc]+` ... libovolný neprázdný řetězec složený ze znaků a, b a c (např. a, abba, acbabcacaa)  
`[^abc]+` ... libovolný neprázdný řetězec, který neobsahuje žádný ze znaků a, b a c (např. defg)  
`\d\d` ... libovolné dvě desítkové číslice, např. 42; totéž co `\d{2}`  
`\w+` ... slovo: neprázdná posloupnost alfanumerických znaků a podtržítek, např. foo, 12bar8 a foo_1  
`100\s*mk` ... řetězce 100 a mk oddělené libovolným počtem bílých znaků (mezery, tabulátory, nové řádky)  
`abc\b` ... abc, za kterým následuje hranice slova (např. v abc!, ale ne v abcd)  
`perl\B` ... perl, za kterým nenásleduje hranice slova (např. v perlert, ale ne v perl stuff)  
