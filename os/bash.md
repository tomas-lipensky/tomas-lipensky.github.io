---
title: Bash
---

## Odkazy

[https://tldp.org/LDP/Bash-Beginners-Guide/html/](https://tldp.org/LDP/Bash-Beginners-Guide/html/) ... Bash pro začátečníky  

## Proměnné

### Typ znak

`promenna="Ahoj svete"` ... definice proměnné  
`: ${aaa?Promenna neni nadefinovana}` ... ověří, zda je proměnná `aaa` nadefinována, jinak vyskočí s RC 1 a textem: `aaa: Promenna neni nadefinovana`  
`echo ${ccc:?chyba}` ... neprovede `echo`, když proměnná `ccc` neexistuje, nebo je nulová, vyskočí s RC 1 a textem `ccc: chyba`  
`echo ${promenna-"vychozi"}` ... vypíše proměnnou, když je definovaná, jinak text "vychozi", lze použít i příkaz `whoami`, nebo proměnnou `$HOSTNAME`.  
`echo ${retezec:-ahoj}` ... vypíše proměnnou `retezec`, pokud je prázdná, nebo nenadefinovaná, jinak vypíše "ahoj"  
`echo ${retezec:=ahoj}` ... vypíše proměnnou `retezec`. Pokud je prázdná, nebo nenadefinovaná, nadefinuje ji na "ahoj" a vypíše "ahoj"  
`echo ${retezec:+cau}` ... vypíše "cau", pokud je proměnná `retezec` nadefinovaná a neprázdná (opak operátoru `-`)  
`echo ${promenna:3}` ... vypíše proměnnou `promenna`, vynechá první 3 znaky  
`echo ${promenna:3:3}` ... vypíše proměnnou `promenna`, vynechá první 3 znaky, napíše jen následující 3 znaky  
`echo ${promenna/svete/chlape}` ... vypíše proměnnou `promenna`, nahradí výskyt slova "svete" za "chlape"  
`echo ${promenna#A*j}` ... smaže z textu počáteční nejkratší možný pattern ze začátku textu, vypíše jen konec bez patternu  
`echo ${promenna##A*j}` ... smaže z textu počáteční nejdelší možný pattern ze začátku textu, vypíše jen konec  
`echo ${promenna%A*j}` ... smaže z textu koncový nejkratší možný pattern z konce textu, vypíše jen začátek bez patternu  
`echo ${promenna%%A*j}` ... smaže z textu koncový nejdelší možný pattern z konce textu, vypíše jen začátek  
`echo ${promenna/aaa/j}` ... v proměnné `promenna` nahradí jeden výskyt podřetězce `aaa` za `j`  
`echo ${promenna//aaa/j}` ... v proměnné `promenna` nahradí všechny výskyty podřetězce `aaa` za `j`  
`echo ${promenna/#*a/j}` ... v proměnné `promenna` nahradí začáteční výskyt podřetězce `*a` za `j`, ekvivalent `^*a`  
`echo ${promenna/%*a/j}` ... v proměnné `promenna` nahradí koncový výskyt podřetězce `*a` za `j`, ekvivalent `*a$`  
`echo ${!a*}` ... vypíše všechny proměnné, které začínají na "a"  
`echo ${!aaa}` ... když proměnná `aaa` obsahuje název jiné proměnné, tak vypíše hodnotu odkazované proměnné  
`echo ${#promenna}` ... vypíše počet znaků  
`unset promenna` ... smaže (oddefinuje) proměnnou  

### Typ pole

`declare -p pole`  
`pole=(asi jeden clovek)` ... definice pole  
`declare -p pole1=(a v c)` ... jiná definice pole  
`echo ${pole[1]}` ... vypíše druhý člen pole  
`declare -p pole` ... vypíše typ proměnné a její hodnotu  

### Typ celé číslo

`declare -i cislo=10`  

### Konstanty

`readonly PI=3.14` ... definice konstanty, nedá se změnit  

## Speciální zařízení

`cat </dev/tcp/time.nist.gov/13` ... otevře spojení na server `time.nist.gov` port 13, vypíše čas  

`echo "HEAD / HTTP/1.0" >/dev/tcp/tomas.lipensky.cz/80` ... ping na URL  

`exec 5<>/dev/tcp/www.net.cn/80`  
`echo -e "GET / HTTP/1.0\n" >&5`  
`cat <&5` ... jako telnet  
