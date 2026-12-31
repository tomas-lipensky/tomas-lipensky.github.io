---
title: UNIX - awk
---

## Externí odkazy

[Úvod do awk](http://www.well.ox.ac.uk/~johnb/comp/awk/awk.html)  
[AWK na DW](http://www.ibm.com/developerworks/linux/library/l-awk1/index.html)  
[Malý kurz (en)](https://www.linkedin.com/learning/awk-essential-training?storeRef=voyager_feed_cymbii_learning&trk=n-feed-course-learning)  

## Přepínače

`-F"\t"` ... nastaví Field Separator na tabulátor (vstupní oddělovač)  
`-v LANG=$LANG` ... převede systémovou proměnnou `LANG` na proměnnou v awk  
`-f prikazy_awk.txt` ... spustí příkazy awk ze souboru `prikazy_awk.txt`  

## Proměnné

`NR` ... Number of Rows – počet řádků  
`NF` ... Number of Fields – počet slov na řádku  
`RS` ... Record Separator – znak oddělující řádky  
`RT` ... Record Terminator – znak ukončující záznamy  
`OFS` ... Output Field Separator – oddělovač slov na řádku na výstupu  
`FS` ... Field Separator – na vstupu, definuje se i přepínačem `-F`  
`ORS` ... Output Rows Separator – oddělovač řádků  
`ENVIRON["HOME"]` ... hodnota proměnné `$HOME` z prostředí  
`IGNORECASE=1` ... hodnota, nastavující, že se budou ignorovat rozdílné velikosti písmen při hledání  
`PROCINFO["pid"]` ... pid procesu  

## Podmínky

`if ( podminka ) { prikazy; } else { prikazy; }`  
`(podminka)?(prikaz):(prikaz) student-marks`  

## Funkce

`length() = length($0)` ... délka řetězce  
`rand()` ... náhodné číslo v intervalu 0,1  
`toupper()` ... převede na velká písmena  
`tolower()` ... převede na malá písmena  
`match($0,"ss")` ... vrátí pozici v textu `$0`, kde se nachází regulární výraz "ss"  
`gsub(/a/,"b",$0)` ... nahradí v `$0` všechna a za b (nevypíše, je třeba použít `print`)  
`sub(/a/,"b",$0)` ... nahradí v `$0` první a za b (nevypíše, je třeba použít `print`)  

## Příklady

[`awk`](http://people.cs.uu.nl/piet/docs/nawk/) ... programovatelný editor textu ze stdin do stdout  
`awk '/^22/ || /^13/'` ... jen řádky, co začínají 22 nebo 13  
`awk '$1=="1",$1=="10"'` ... jen řádky, co 1. slovo je mezi 1 a 10  
`awk '!/^#/ && $2 == "162/udp"' /etc/services` ... najde řádky, které nezacínají znakem `#` a druhé slovo je 162  
`awk 'FS=":" $2=="mopb4sminim" { OFS=';' ; ORS="\n\n" } { print $5,$6 }'` ... vypíše 5. a 6. slovo z řádku oddělené středníkem, každý řádek oddělený 2 entery, kde 2. slovo je `mopb4sminim`, oddělovač slov je `:`  
`awk 'BEGIN { print "Counting of 'mopb4sminim'" } /mopb4sminim/ { ++aaa } END   { print "'mopb4sminim' appears " aaa " times" }'` ... sečte výskyty slova `mopb4sminim`  
`awk ' {split($1,TAB,".");printf("%s.ini",TAB[1]) }'`  
`awk -F"\"" ' { print $2 } '` ... napíše 2. slovo, kde oddělovač je `"`  
`echo "12345678" | awk '{ print substr($0,2,3) }'` ... vypíše 2. až 2+3 písmeno: 234  
`awk ' { printf("%s%s%s",substr($1,2,1),substr($1,4,1),substr($1,6,1)) } '`  
`awk  ' $0~"java" { for (i=1; i<=NF; i++) if ($(i) ~ "app-name") print substr($(i),12,20)  }'` ... na řádcích obsahujících "java" vypíše slova, kde se nachází "app-name", ale jen 12.–32. znak  
`awk -F"," '{ printf ("%s.%s\n",$2,$3) }'` ... vypíše 2. a 3. pole oddělené ve zdroji čárkou a ve výstupu tečkou a odentruje  
`awk '{if ($0 ~ /-W/) sub(/AA/,"CONFIG",$0)}1'` ... pokud řádek obsahuje řetězec `-W`, pak nahradí první výskyt `AA` na `CONFIG`  
`awk '{ if (NF > 1) print $(NF-1),$NF ; else print $NF; }'` ... vytiskne poslední 2 slova na řádku  
`awk 'NR == 22'` ... vypíše řádek 22  
`awk '$1 !~ /^#/ && $0 ~ /[^ ]/ {print $2+$3+$4,"\t",$1}' filename.txt` ... přečte soubor, ignoruje řádky, které začínají mezerou či mřížkou, a sečte 2., 3. a 4. hodnotu každého řádku  
`awk 'ORS=NR%3?",":"\n"' student-marks` ... změní oddělovač řádků na čárku, každý třetí na enter  
`awk '/^\[DEFAULT\]/{f=1;}f && /^maxretry =/{print "maxretry = "x;f=0;next}1' x=$NUMBER_OF_RETRIES file` ... editace konfigu – po sekci `[DEFAULT]` se zamění první výskyt
