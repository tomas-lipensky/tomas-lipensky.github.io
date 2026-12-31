---
title: UNIX – Příkazy
---

## Odkazy

[1-liners](https://github.com/pkrumins/bash-one-liners/blob/master/part1.txt) 1. část jednořádkových příkazů P.Kurminsea  
[1-liners](https://github.com/pkrumins/bash-one-liners/blob/master/part2.txt) 2. část jednořádkových příkazů P.Kurminsea  
[1-liners](https://github.com/pkrumins/bash-one-liners/blob/master/part4.txt) 3. část jednořádkových příkazů P.Kurminsea  
[Linuxjournal.com](http://www.linuxjournal.com/)  

## Obrazovka

`echo` ... napíše na obrazovku text  

`clear` ... vyčistí screen  
`tty` ...  ukáže, která konzole je aktivní  
`stty` ... ukáže a mění parametry terminálu  
[screen](http://www.unixwerk.de/unix/screens.html) ... multitasking terminálu v jednom procesu  

## Procesy

/proc/$pid/fd/* ... seznam otevřených souborů daným procesem  
`at` ... jednou spouštěný proces  
`batch` ... spustí se proces, když systém není vytížen  
`bg` ... rozjetí procesu a převedení do pozadí  
`crontab` ... pravidelně spouštěné procesy  
`disown -h %1` ... zproští vlastnictví k procesu na pozadí (proces se neukonči odlogováním)  
`exec skript` ... nahradí aktuální běhové prostředí (tedy např. skript, shell atd) spuštěním příkazu "skript"  
`fg` ... návrat přerušeného procesu do popředí  
`ipcs` ... (interprocess communication status) ukazuje meziprocesorovou komunikaci  
`ipcrm` ... uvolnění meziprocesorové sdílené paměti?  
`jobs` ... seznam přerušených procesů  
`kill` ... zabití procesu  
`kill -HUP 393442` ... restartuje proces, pokud to umí, např. sshd  
`kill -STOP 1234` ... pozastaví proces  
`kill -CONT 1234` ... znovu oživí proces  
`lsof -nP` ... seznam otevřených souborů různými procesy  
`nice` ... mění prioritu spouštěných procesů  
`nohup` ... spuštění procesu na pozadí a ten není dítě shellu  
`ps` ... seznam procesů  
`ps -e f` ... podrobný stromový seznam procesů  
`ps xvvv` ... podrobný popis parametrů u procesů (množství paměti, kterou zabírá atd.)  
`ldd` ... seznam knihoven, které používá daný proces  
`ldconfig` ... v daném adresáří nainstaluje novou knihovnu (nejčastěji /usr/lib)  
`LD_LIBRARY_PATH` ... proměnná prostředí, kde jsou cesty ke knihovnám  
`LIBPATH=/opt/freeware/lib/:/opt/IBM/ldap/V6.3/lib:/usr/lib` ... cesty ke knihovnám, nejlépe danou proměnnou exportovat (export)  
`strace mail` ... spustí mail a zobrazuje kód  
`strace -p 123` ... zobrazuje kód procesu s PID 123  
`wait 1234` ... počká až proces 1234 pošle Return Code  
`proces &` ... spustí proces na pozadí  
`proces |&` ... spustí proces na pozadí, vstupy a výstupy jdou do procesu (například ksh |&)  
`echo $$, $!` ... napíše PID aktuálního procesu a posledního procesu na pozadí  
`echo $-` ... přepínače aktivního shellu  
`$PPID` ... PID rodičovského procesu  

## Knihovny

Objekty (soubory s příponou .o) jsou zkompilovány kódy – knihovny, které lze linkovat ke spustitelným souborům. Jsou ve formátu ELF (Executable and Linked Format).
Ke kompilaci a linkování je třeba také hlavičkový soubor s příponou .h.
Knihovny lze zabalit do archivu knihoven (program ar, koncovka .a), jsou to statické knihovny – přilinkují se v době kompilace do kódu spustitelného programu.
Shared object libraries (koncovka .so) jsou dynamické knihovny, zkompilovány s parametry fPIC (Position Independent Code), které se linkují k programům dynamicky až během zavádění či běhu.  

`ar -t -v /usr/lib/x86_64-redhat-linux5E/lib64/libanl.a` ... ukáže obsah archivu statických knihoven (seznam které knihovny obsahuje archiv .a)  
`export LIBPATH=/opt/freeware/lib/:/opt/IBM/ldap/V6.3/lib:/usr/lib` ... konfigurace cest k dynamickym knihovnam  
`export LD_LIBRARY_PATH=/opt/freeware/lib/:/opt/IBM/ldap/V6.3/lib:/usr/lib` ... konfigurace cest k dynamickym knihovnam  
`export LD_RUN_PATH=/opt/freeware/lib/:/opt/IBM/ldap/V6.3/lib:/usr/lib` ... konfigurace cest k dynamickym knihovnam  
`ldd /usr/bash` ... vypíše, které dynamické knihovny používá daný binární spustitelný soubor  
`ld -G *.o -o libfoo.so`  ... linkuje knihovny (objekty) do libfoo.so  
`ldconfig -p` ... vylistuje knihovny a lokace, které se mohou používat  
`/etc/ld.so.conf` ... konfigurace cest k dynamickým knihovnám  
`nm /lib/ld-2.12.so` ... vypíše statické funkce a objekty ze zadané knihovny  
`nm --dynamic` ... vylistuje dynamické objekty (funkce, konstanty)  
`objdump -a /usr/lib/libcupscgi.so.1` ... vylistuje z jakých knihoven se skládá archiv či knihovna  
`objdump -x /usr/lib/libcupscgi.so.1` ... vylistuje hlavičky a závislosti na jiné dynamické knihovny  
`readelf -s /usr/lib/libcupscgi.so.1` ... vylistuje funkce a objekty z knihovny (jako nm -D)  

## Uživatelé

`newgrp` ... změní aktuální skupinu uživatele  
`finger` ... info o uživateli  
`id (uzivatel)`... zobrazí info o (aktuálním) uživateli  
`last` ... výpis posledních loginů uživatelů (/var/adm/wtmp)  
`lastb` ... výpis posledních špatných přihlášení (/var/log/btmp)  
`logname` ... vypíše id přihlášeného uživatele  
`passwd` ... zmena hesla  
`su` ... (switch user) změní uživatele  
`sudo` ... pod jiným uživatelem provede příkaz  
`/etc/sudoers` ... konfigurace  
`visudo` ... editace /etc/sudoers  
`w` ... seznam právě přihlášených uživatelů  
`who` ... seznam právě přihlášených uživatelů  
`whoami` ... login aktuálního uživatele  

## Čas

`date` ... zobrazení, změna datumu  
`cal` ... zobrazení kalendáře  

## Disky, filesystémy

`pwd` ... aktuální adresář  
`df` ... disk free – ukáže volné místo na primountovaných discích  
`du -smx .[!.]*` ... disk usage – ukáže kolik zabírá který soubor v aktuálním adresáři na disku, včetně skrytých  
`fsck` ... (File system check) Kontrola a oprava struktury disku  
`sync` ... synchronizuje disk  
`mt` ... (magnetic tape) ovládá magnetickou pásku
`swpon -a` ... aktivuje definované swapdisky  

## Soubory, adresáře

`cat` ... vypíše obsah souboru  
`cd` ... (change directory) změna adresáře  
`chmod` ... změna práv souboru  
`chown` ... (change owner) změna vlastníka souboru  
`chgrp` ... (change group) změní skupinu uživatele  
`chroot /home/aaa` ... změní v prostředí kořenový adresář. / bude v /home/aaa  
`cksum soubor` ... spočítá CRC souboru soubor  
`cmp` ... napíše první rozdílný bit 2 zadaných souborů  
`cp` ... (copy) kopíruje soubor do jiného adresáře  
[cpio](http://www.mppmu.mpg.de/Introduction/general/subsubsection2.5.8.2.2.html) ... copy to i/o devices  
`cpio -idmv &lt; soubor.cpio` ... rozbalí soubory z cpio archivu  
`cpio -itv &lt; soubor.cpio` ... vylistuje archiv soubor.cpio  
`cpio -ov &lt; filenames &gt; /dev/rfd0` ... zkopíruje soubory na disketu  
`find . -print | cpio -ov > aaa.cpio` ... zkopíruje všechny soubory v adresáři i  podadresárich  
`dd conv=noerror,sync if=/dev/fd0 of=(filename)` ... načte disketu do souboru, ignoruje chyby disku  
`diff` ... (differences) najde rozdíly v zadaných souborech  
`dump` ... zálohování souborů a FS  
`file` ... rozpoznání zadaného souboru  
[find](http://www.softpanorama.org/Tools/Find/find_mini_tutorial.shtml) /home/user -name aaa.txt ... program pro vyhledávání souborů na disku podle různých parametrů  
find / \( -user RO45853 -o \( -perm -0040 -o -perm -0020 -o -perm -0010 \) \( -group IBMAdmin -o -group bin -o -group sys \) \) -type d -ls ... složitější podmínka pro find  
`gzip` ... de/komprese do souboru gz  
`install -m 755 soubor /kam` ... zkopíruje soubor do lokace kam a přiřadí mu přístupová práva  
`ls` ... (list) výpis seznamu souborů v daném adresáři  
`ln` ... (link) vytvoří zástupce k souboru  
`mkdir` ... (make directory) vytvoří adresář  
`more` ... vypíše obsah souboru s čekáním po stránce  
`mv` ... (move) přesune soubor do jiného adresáře  
`ncheck` ... ukáže jméno souboru podle idonde  
`rm` ... (remove) vymaze soubor  
`pax` ... alternativa pro cpio a tar  
`rmdir` ... (remove directory) smaže adresář  
`stat file.txt` ... informace o souboru – velikost, inode, přístupy atd.  
[tar](http://www.computerhope.com/unix/utar.htm) ... (tape archiver) ulozeni souboru do jednoho souboru  
`tar cvf - abc | gzip > abc.tar.gz` ... balení a komprimování jedním příkazem  
`touch` ... vytvoření prázdného souboru, změna času přiřazených k souboru  
`umask 077` ... nastaví defaultní práva pro nové soubory (vypne všechny defaultní přepínače pro skupinu a ostatní)  
`wc` ... (word count) spočítá počet bytů, slov a řádků  
`which x y` ... který soubor se spustí zadáním příkazu x a y  
`whereis x y` ... kde se nachází spustitelný soubor x a y  
`whence x y` ... kde se nachází, včetně aliasu spustitelný soubor x a y  
`zcat` (compress, uncompress) ... čtení zkompresovaného .Z, .gz souboru, komprese, dekomprese  
`zip` ... komprese, dekomprese do .zip  

## Komunikace

`mail` ... čtení pošty  
`mail a@b.c` ... napíše mail na adresu a@b.c (konec ctrl-d)  
`talk` ... chat s jiným přihlášeným uživatelem  
`wall` ... napíše zprávu všem přihlášeným uživatelům (konec ctrl-d)  
`echo Hello > /dev/pts/0` ... pošle Hello na konzoli pts/0 (ukáže se v daném terminálu na obrazovce)  
`write` ... pošle řádky textu přihlášenému uživateli (konec ctrl-d)  

`wget http://www.seznam.cz` ... stáhne html stránku do souboru  
[curl](http://curl.haxx.se/docs/manual.html) -u user:passwd ftp://machine.domain:port/full/path/to/file ... stáhne soubor s ftp serveru  
`curl -u username: --key ~/.ssh/id_dsa --pubkey ~/.ssh/id_dsa.pub scp://shell.example.com/~/personal.txt` ... stáhne soubor přes ssh  
`curl --cert cert.pfx --cert-type P12 -v https://server/` ... použije vlastní TLS klíč ke spojení, když se používá mTLS  
`curl --cert cert.crt --key cert.key -v https://server/` ... použije vlastní TLS klíč ke spojení, když se používá mTLS, akorát v PEM formátu  
`curl --ftp-ssl ftp://files.are.secure.com/secrets.txt` ... stahování přes sftp  
`curl -u user:passwd -x my-proxy:888 http://www.get.this/` ... stahování přes proxy  
`curl -o aaa.html http://mypage.org/bbb.html` ... uložit stránku do souboru aaa.html
`curl -O http://www.seznam.cz` ... stáhne stránku do souboru  
`curl -T - http://www.upload.com/myfile` ... nahraje standardní vstup na stránku (Musí tam být "PUT" značka)  
`curl -d "name=Rafael%20Sagula&phone=3320780" http://www.where.com/guest.cgi` ... Pošle metodou POST data  
`curl -X POST -H "Content-Type: application/json" -d {name=a; password=b}` ... posílání JSONu  
`curl -F "file=@cooltext.txt" -F "yourname=Daniel" -F "filedescription=Cool text file with cool text inside" http://www.post.com/postit.cgi` ... odešle soubor a vyplní pole na stránce  
`curl -A 'Mozilla/3.0 (Win95; I)' http://www.nationsbank.com/` ... tváří se jako mozilla  
`curl --verbose --header 'Host: www.example.com' 'http://10.1.1.36:8000/the_url_to_test'` … Použití virtuální domény na IP adrese  
`curl -w "$i: %{time_total} %{http_code} %{size_download} %{url_effective}\n" -o "/dev/null" -s http://address.cz/test.html` ... výpis custom informací k requestu (čas odezvy, http kód, velikost) – dobré pro performance testy  

## vstup/výstup

[awk](awk.html) ... programovatelný editor textu z stdin do stdout  
`du -smx .[!.]* | awk '{if( $1 > 10){print $2}}` ... pokud první slovo je > 10, vypíše druhé slovo  
`du -h . |awk '{if(index($1,"G") > 0){print $0}}'` ... vypíše řádky, kde první proměnná s písmenem G je větší než nula  
`cat rc.tcpip | awk '{if ($2 ~ /xntpd/) sub(/^#/,"",$1)}1' > rc.tcpip` ... odkomentuje # xntpd  
`{ rm rc.tcpip && awk '{if ($2 ~ /xntpd/) sub(/^#/,"",$1)}1' > rc.tcpip; } < rc.tcpip` ... totéž  
`cut` ... z každého řádku ukáže pouze určité sloupce  
`cut -c 1-8 aaa.txt`   ... napíše prvních 8 znaků z řádku
`cut -d ' ' -f 1,2,5`  ... Vypíše 1., 2. a 5. pole oddělené mezerou
`egrep` ... (enhanced grep) umí funkci RegExp  
`fgrep` ... (fast grep) rychlejší grep – vyhledává jen slova  
[grep](http://www.techonthenet.com/unix/basic/grep.php) ... filtruje ze vstupu řádky, které obsahují nějaký text zadaný [regulárními](http://www.robelle.com/smugbook/regexpr.html) [výrazy](http://www.panix.com/~elflord/unix/grep.html)  
`grep -l "ABC" *.txt` ... seznam všech textových souborů, které obsahují řetězec ABC  
`head` ... prvních 10 (několik) řádků ze vstupu  
`printf` ... tisk formátovaných textů  
`LEN=20 ; printf -v char  "%${LEN}s" ""; echo ${char// /-}` ... napíše 20x pomlčku  
`printf "%5sahoj"` ... 20x mezera + ahoj  
`rew` ... vypíše pozpátku, co se do něj pošle  
[sed](http://4bcad.com/doc/notes/sed) ... (stream editor) edituje tok textu  
`sed -e 'rozsah1PRIKAZ1;rozsah2PRIKAZ2'` ... provede posloupnost příkazů na posloupnosti rozsahů  
`sed -ne '/TOM!/s/kde je TOM? /;1,5p'` ... na řádcích, kde není řetězec TOM, napis na začátek "kde je TOM", vytiskni jen prvních 5 řádků  
`sed 's:$:\r:' -i soubor` ... převede unixový soubor na dosový  
`sed 's/\s\{2,\}/ /g;s/^ //g;' -i soubor` ... Provede 2 substituce – smaže vícenásobné bílé znaky a mezery na začátku řádku  
`sed '/^$/d'` ... smaže prázdné řádky  
`sed -i '/Windows/d' /tmp/data.txt` ... Smaže řádky se slovem Windows přímo v souboru data.txt  
`sed '/WORD1/,/WORD2/d'` ... smaže všechny řádky mezi slovem WORD1 a WORD2 včetně těchto 2 řádků  
`sed -n 22p` ... vypíše 22. řádek  
`sed '1iaaa' soubor` ... vloží řádek před první řádek a napíše text aaa  
`sed '/^{/,/^}/!d'` ... vytiskne vše mezi první složenou a poslední složenou závorkou (před a po smaže) – Vyselektuje JSON  
`sort` ... třídí řádky ve výpisu  
`sort -k 3` ... třídí podle třetího slova  
`sort -t : -k 2 -n` ... numericky třídí podle druhého slova odděleného znakem :  
`string /etc/fstab` ... ukáže soubor /etc/fstab, netisknutelné znaky neukáže  
`tail (-f)` ... posledních 10 (± několik) řádků ze vstupu (permanentně)  
`tee` ... standardní vstup vstup pošle na st. výstup i do souboru  
`tr` ... převede/smaže některé znaky  
`tr '[A-Z]' '[a-z]'` ... převede velká písmena na malá  
`tr ";" "\n"` ... zamění středník za nový řádek  
`tr -d '\r' &gt; input.file &lt; output.file` ... převede dosový textový soubor na unixový  
`uniq` ... maže duplicitní řádky  
`wc` ... počítá řádky, slova
`ls >/tmp/ls 2> &1` ... výstup, i výstup chyb jde do /tmp/ls  
`script -c bash vystup.txt` ... přesměruje veškerý výstup i do souboru. -t jsou časové značky  

## shell

`alias l='ls -l'` ... přezdívka l je místo ls -l
`echo $$ $_ $(date + &quot;%m&quot;)` ... napíše PID procesu, poslední příkaz(výstup) a minutu  
`echo $(( 10+10 ))` ... součet 10+10  
`echo ${AAA}` ... vypíše proměnnou AAA  
`M=aa;aa=5;eval echo \${$M}` ... vyhodnocení proměnné odkazující na proměnnou  
`typeset l AAA`... změní písmena v proměnné AAA na malá
`echo ${#AAA}` ... vypíše délku proměnné AAA  
`echo $0 $# $*` ... napíše jméno aplikace, počet parametrů, všechny parametry  
`echo $? $! $1` ... napíše poslední exit hodnotu, pid poslední bg aplikace, první argument  
`(sleep 6000) & sleep 2 ; kill $!` ... timeout pro příkaz – ukončí příkaz po 2 sekundách, pokud se nedokončí  
echo [${num:5:7}](http://www.softpanorama.org/Scripting/Shellorama/Reference/string_operations_in_shell.shtml) ... vypíše 5 až 7 znaků z proměnné $num  
`${promenna/CO/ZACO}` ... zamění první řetězec CO za ZACO  
`${promenna//CO/ZACO}` ... zamění všechny řetězce CO za ZACO  
`B=1;A=B;C=${!A}` ... nepřímý odkaz. Udělá jakoby C=$($A) (to samé co eval C=\$$A)  
`aaa="ahoj"; echo $aaa; echo ${aaa}` ... přiřazení a výpis proměnné  
`pole[0]="cau"; echo ${pole[0]}` ... definování prvku pole, výpis  
`set A X 1 2 3 d e f` ... nadefinuje pole X skládající se z prvků 1 2 3 d e f
`set +A X a b c` ... přepíše prvních 3 prvky pole X na a b c
`unset X` ... zruší pole  
`typeset X[0]="1" X[1]="2" X[2]="a"` ... dalsi definice pole X  
`typeset -u X` ... převede všechny prvky z pole X do velkých písmen  
`typeset -L2 X` ... všechny prvky ořízneme na 2 znaky  
`typeset -A Y[A]=a Y[B]=b` ... definice asociativního pole  
`echo "${pole[*]), ${#arrname[*]}"` ... vypíše všechny prvky pole a jejich počet, kornshel dovoluje max.4096 prvků  
`${array}`, `$array` ... prvek 0 z pole array  
`${array[n]}` ... prvek n z pole array  
`${array[n+2]}` ... prvek n+2 z pole  
`${array[$i]}` ... prvek $i z pole  
`${array[*]}`, `${array[@]}` ... Všechny prvky z pole  
`${#array[*]}`, `${#array[@]}` ... Počet prvků v poli  
`${#array[n]}` ... Délka prvku n z pole array  
`${!array[*]}`, `${!array[@]}` ... všechny indexy inicializovaných prvků pole  
`${!array[*]:n:x}` ... x prvků pole počínaje prvkem n  
`${!array[@]:n}` ... Všechny prvky z pole začínaje prvkem n  
`echo ${aaa:-"ahoj"}` ... vypíše proměnnou aaa pokud existuje, pokud ne tak "ahoj"  
`echo ${aaa:+"ahoj"}` ... vypise "ahoj", pokud promenna aaa existuje  
`echo ${aaa:?"aaa not defined"}` ... vypíše ahoj, nebo vyskočí s hláškou "aaa not defined"  
`echo ${aaa:="ahoj"}` ... vypíše aaa, pokud existuje. Pokud ne, tak se aaa přiřadí ahoj a pak se vypíše  
`echo ${aaa:%.*}` ... v proměnné smaže nejmenší možný výskyt regulárního výrazu .* od konce  
`echo ${aaa:.*}` ... v proměnné smaže největší možný výskyt regulárního výrazu .* od konce  
`echo ${aaa:#.*}` ... v proměnné smaže nejmenší možný výskyt regulárního výrazu .* od začátku  
`echo ${aaa:bbb:##*:}` ... v proměnné smaže nejmenší možný výskyt regulárního výrazu .* od začátku (nechá jen :)  
`IFS=":"; for i in "a:b:c"; do echo $i; done` ... nastaví oddělovač :  
`${variable//pattern1/pattern2}` ... Nahradí všechny výskyty výrazu pattern1 za pattern2 v proměnné  
`${variable/pattern1/pattern2}` ... Nahradí první výskyt výrazu pattern1 za pattern2 v proměnné  
`${variable/#pattern1/pattern2}` ... Nahradí první výskyt  výrazu pattern1 za pattern2 v proměnné, jestliže proměnná začíná výrazem pattern1  
`${variable/%pattern1/pattern2}` ... Nahradí poslední výskyt  výrazu pattern1 za pattern2 v proměnné, jestliže proměnná končí výrazem pattern1  
`${variable:start}` ... Vrátí proměnnou začínající na pozici start až do konce proměnné  
`${variable:start:length}` ... Vypíše z proměnné lenght znaků začínajících na pozici start  
`env` ... zobrazí proměnné prostředí  
`envsubst <vstup.txt >vystup.txt` ... vysubstituuje text $X a ${X} za hodnoty systémových proměnných  
`export AAA` ... proměnnou AAA vyexportuje pro potomky  
`exit 0` ... ukončí skript/shell s return codem 0  
`fc` ... (fix command) prace s historii shellu  
`fc -c` ... r ... posledni prikaz  
`fc -l 1` ... seznam všech příkazů od prvního  
`help` ... nápověda k vestavěným příkazům  
`history` ... výpis celé historie příkazů  
`let "SOUCET = $AAA + 1"` ... Přičte k proměnné AAA 1 a přiřadí výsledek proměnné SOUCET  
`logout` ... odhlášení z shellu  
`pwd` ... vypise aktualni adresar  
`read` ... přečte vstup ze standardního vstupu  
`while read line; do echo $line; done &lt; a.txt` ... čte soubor řádek po řádce  
`while read line; do echo $line; done &lt; &lt;(ls)` ... čte výstup z příkazu řádek po řádku (bash)  
`return 1` ... ukončí funkci a vrátí RC=1  
`shift` ... přesune $n na $n-1  
`set -o` ... zobrazí mód editace příkazové řádky  
`set` ... vypise promenne  
`shopt` ... zobrazuje nastavení shellu  
`sleep 2` ... shell počká 2 sekundy  
`test $a -eq 100` ... porovnávání a testování proměnných a souborů – vrátí 0 pokud proměnná a je rovna 100  
`[ $test = a@(123 ]( $test = a@(123 )` ... zavorky misto test  
`[ $date =~ ^[0-9]{8}$ ](  $date =~ ^[0-9]{8}$ )` ... regularni byrazy  
`timeout 60s wait 3000` ... timeout pro prikazy - ukonci po 60 sekundach pokud prikaz neskonci  
`type sh` ... napise, jako jako co shell interpretuje sh  
`ulimit` ... nastaveni a zobrazeni omezeni shellu  
`unalias` ... zruší přezdívku  
`unset` ... zruší proměnnou  
[promenne prostredi shellu](http://www.kingcomputerservices.com/unix_101/understanding_unix_shells_and_environment_variables_part_2.htm)  
`xargs prg` ... Přečte řádky z stdin předá je jako argumenty programu prg  
`ls | xargs -t -I {} mv {} {}.old` ... příklad :-)  
[set -o emacs](http://www.unixwerk.de/unix/ksh_emacs.html) ... přepne ksh do emacs ovládání  

## programování (podmínky)

`cd a &amp;&amp; echo jsem v a` ... pokud se povede cd a, pak udělej druhý příkaz  
`cd a || echo nejsem v a` ... pokud se nepovede cd a, pak udělej druhý příkaz  
[test](http://wiki.bash-hackers.org/commands/classictest) ... otestovani podminky  
`if x then y else z fi` ... pokud x, potom y, jinak z  
`read x` ... načte z klávesnice řádek a přiřadí jej proměnné x  
`for x in y do z done` ... proměnné x přiřad postupně prvky z y a vždy proveď z  
`while x; do y done` ... dokud je pravda x pak dělej y  
`until [ podminka ]( podminka ); do příkaz; done` ... dělej, dokud nenastane podmínka  
`exit n` ... ukončí dávku a vrátí výstupní kód n  
`shift` ... posune argumenty doleva  
`prikaz1 && prikaz2` ... pokud se provede prikaz1, pak vykonej prikaz2 a vrat nula, pokud vystup obou je 0  
`prikaz1 || prikaz2` ... pokud se provede prikaz1, pak vykonej prikaz2 a vrat nula, pokud vystup aspon jednoho je 0  
`continue` ... skočí na konec cyklu  
`break` ... ukončí cyklus  
`function aaa { }` ... definování funkce  
`aaa () {}` ... definování funkce  

#### Parametry skriptu

`getopts ":s:a:" PARAMETR` ... vrátí parametr, se kterým byl volán příkaz (-XXX), kde povolené parametry jsou a a s

``` bash
while getopts ":s:ab" PARAMETR; do
    case $PARAMETR in
        a|b    ) echo parametr a nebo b;;
        s    ) echo parametr s ma argument $OPTARG;;
        *    ) echo "Neco jineho"
    esac
done
shift $(($OPTIND - 1)) # pote prvni parametr skriptu bude prvni text bez minuska
```

`$@` parametry v uvozovkách, oddělené mezerou  
`$*` parametry oddělené mezerou  
`$#` počet parametrů  
`$0`, `$1`, ... nultý, první parametr  

## samorozbalovací skripty

článek [Bash Self-Extracting Script](http://www.linuxjournal.com/node/1005818) na Linuxjournal  
[Jak rozbalit soubor ze samorozbalovacího skriptu](http://stackoverflow.com/questions/20758981/self-extracting-script-in-sh-shell)  

## kódování, kryptování, komprese

`echo -n 'Ahoj' | base64` ... enkryptuje text do base64  
`echo -n c2NvdHRsaW51eC5jb20gcm9ja3MK | base64 -d` ... dekryptuje base64 text  
`compress` ... komprese a rozbalení .Z souboru  
`gzip` ... komprese a rozbalení .gz souboru  
`gpg` ... gpg kryptování  
`openssl`  

## ostatní

`basename /a/b/c` ... vrátí jméno souboru, tedy c  
`dirname /a/b/c` ... vrátí cestu, tedy /a/b  
`expr 1 + 2` ... vypočítá 1 + 1  
`$(( 1 + 2 ))` ... to samé  
`let 1 + $cislo` ... to samé
`bc` ... kalkulačka  
`$result=$(print "n=1;for(i=1;i<8;i++)n=i*n;n"|bc)` ... vypočítá 8 faktoriál  
`man`  
`info`  
`telinit n` ... přepne runlevel na číslo n  
`telinit -q` ... ukončí init, např. pro ozkoušení syntaxe  
`shutdown` ... vypnutí, restartování, upozornění na vypnutí  
`uptime` ... Ukáže, jak dlouho systém běží od minulého vypnutí/restartu  
`who -r` ... ukáže momentální runlevel  
`hostname` ... jméno počítače  
`hostname aaa` ... změní jméno počítače na aaa  
`host aaa` ... převede aaa na numerickou adresu a opačně  
`nolookup www.seznam.cz`  
`dig www.seznam.cz`  
`lpc` ... Check and control the printer  
`lpq` ... ukáže obsah tiskové fronty  
`lprm` ... maže z tiskové fronty  
`logger -ip auth.notice -t sshd "Alois se připojil a provádí $SSH_ORIGINAL_COMMAND"` ... zapíše "Alois se připojil a provádí příkaz" do logu událostí ve /var/log/*  
`rup` ... ukáže, jak dlouho běží počítače na síti  
`uname` ... informace o systému a jádru  
`cat /etc/issue` ... informace o OS  
`watch -n 60 ls` ... spustí ls každých 60 sekund  

`ftpwho` ... kdo je připojený na ftp  

## Konverze

`catdoc` ... převod MS Word .doc do txt a tex  

## síťové nástroje

[nc](http://www.g-loaded.eu/2006/11/06/netcat-a-couple-of-useful-examples/) ... netcat  
`nc -vz  -w3 -n 129.39.133.239 9497` ... otestuje, zda je na adrese 129.39.133.239 otevřený port 9495, timeout 3 sec  
`nc -l 3333` ... poslouchá na portu 3333  
`nc 1.2.3.4 3333` ... posílá na port 3333  

#### Transfering files

``` bash
cat backup.iso | nc -l 3333  
nc 192.168.0.1 3333 > backup.iso  
```

#### Transfering – ukazuje progress

``` bash
cat backup.iso | pv -b | nc -l 3333  
nc 192.168.0.1 3333 | pv -b > backup.iso
```

#### Zálohování

``` bash
dd if=/dev/hdb5 | gzip -9 | nc -l 3333  
nc 192.168.0.1 3333 | pv -b > myhdb5partition.img.gz  
tar -czf - /etc/ | nc -l 3333  
nc 192.168.0.1 3333 | pv -b > mybackup.tar.gz  
```

#### Bezpečnost

`cat backup.iso | nc -l 3333`  
`ssh -f -L 23333:127.0.0.1:3333 me@192.168.0.1 sleep 10;`  
`nc 127.0.0.1 23333 | pv -b > backup.iso`  

`nc abc.cz 22 ` ... jako telnet  
`nc -z 192.168.0.1 80-90` #... Port scanner  
`nc -l -p 12345 -e /bin/bash`  #... Přesměrování shellu na port  
`nc -l -p 12345 | nc tomas.lipensky.cz 80 | nc -l 123456`  #... nc jako proxy – port forwarder  
`nc -X 4 -x 129.39.133.102:1080 192.168.13.44 22` #... Otevře tunel přes proxy  

`ssh-keygen -t rsa -b 2048 -f ~/.ssh/id_muj` ... vygeneruje RSA klíč pro SSH  
`ssh-keygen -lf ~/.ssh/id_muj.pub` ... ukáže fingerprint klíče – ukazuje se při verbózním loginování v auth.log  
`ssh-keygen -R SERVERNAME` ... smaže se known_hosts  
`ssh-agent bash` ... spustí bash s ssh-agentem, který umí nahrát do paměti hesla ke klíčům  
`ssh-add ~/.ssh/id_muj` ... po zadání hesla umožní používat certifikát bez hesla  
`ssh-add -l` ... vylistuje klíče v paměti  
`ssh-add -L` ... ukáže veřejný klíč ke klíčům v paměti  
[Nastavení sftp a logování sftp událostí](http://www.the-art-of-web.com/system/sftp-logging-chroot/)  
[/etc/sshd/sshd_config](http://linux.die.net/man/5/sshd_config) ... nastavení ssh daemona, užitečné příkazy = LogLevel, ForceCommand, Match User aaa pravidla,  
`~/.ssh/authorized_keys` ... nastavení klíčů, před klíčem může být omezení, jako třeba command="/bin/ls", from="192.*.*.*", environment="REMOTEUSER=jrhacker"`  
`ssh serverA "bash -s" &lt; ./skript.sh` ... spustí lokální skript na vzdáleném počítači  
`ssh -X server` ... povolí X11 forwarding, nastaví DISPLAY a xauth. X11Forwarding musí být povoleno v /etc/ssh/sshd_config. Při sudo se musí použít xauth  
xauth add $(xauth -f ~USER/.Xauthority list|tail -1) ... nastaví xauth pro forwardování X11 paketů  
`autossh -X -L 5432:remote_DB_server:5432 -R 873:local_RSYNC_server:873 user@remote_ssh_server` ... jako ssh -L -R (socks proxy), ale obnovuje tunel po skončení sezení
