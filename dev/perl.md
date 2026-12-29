---
title: Perl
---

## Externí odkazy

[Systémové proměnné](perl-promenne.html)  
[Jednořádkové perlici](http://www.catonmat.net/download/perl1line.txt)  
[Programujeme v PERLu - I](http://www.abclinuxu.cz/clanky/programovani/programujeme-v-perlu-i)  
[Programujeme v PERLu - II](http://www.abclinuxu.cz/clanky/programovani/programujeme-v-perlu-ii) na ABCLinuxu  
[PAR](http://search.cpan.org/~rschupp/PAR/lib/PAR/Tutorial.pod) - Perl Archive - tvorba spustitelných binárních souborů na Windows a Linux  
[perl.org](http://www.perl.org/)  
[perl.com](http://www.perl.com/)  
[http://www.perlhowto.com/](http://www.perlhowto.com/)  
[- CPAN: Comprehensive Perl Archive Network](http://www.cpan.org/)  
[http://perldoc.perl.org/](http://perldoc.perl.org/)  
[Kniha Modern Perl](http://www.root.cz/knihy/modern-perl/)  
[Perl introduction](http://www.well.ox.ac.uk/~johnb/comp/perl/intro.htm)  
[Obsáhlý seriál na linuxsoft.cz](http://www.linuxsoft.cz/article.php?id_article=1867)  
[Perl Best Practice](http://buhoz.net/public/books/lenguajes/perl/Perl.Best.Practices.Jul.2009.pdf)  
[Perl for Sysadmins](http://docstore.mik.ua/orelly/perl/sysadmin/)  

## Binárky Perlu

`perl -e 'print scalar localtime(1234567890),"\n"'` ... převede čas v sekundách do čitelné podoby  
`perl -e 'print crypt("mypassword","Bz");'` ... zahashuje "mypassword" pro použití v /etc/shadow  
`perl -pi -e 's/\r\n/\n/g' input.file` ... převede DOS textový soubor do UNIX formátu  
`perl -e '$now=time;$then=$now-(24*60*60*60);while(<>){split /\s+/;(@_[7]>=$then)&& print;}'`  
`perl -e "print join(\"\n\", @INC);"` ... ukáže cesty ke knihovnám  
`pp -o skript.exe skript.pl` ... vytvoření binárky (vyžaduje balíček PAR::Packer) - balík s knihovnami, perl.exe atd. se rozbalí do tempu a pak spustí  

`perldoc -v '$"'` ... nápověda o proměnné $"  
`perldoc -f printf` ... nápověda o příkazu printf  
`perldoc -q read` ... najde "read" v FAQ perlu  
`perldoc Data::Dumper` ... nápověda k modulu  
`perldoc -l Data::Dumper` ... ukáže soubor modulu  
`perldoc -m Data::Dumper` ... ukáže obsah modulu  
[perl2exe](http://www.indigostar.com/perl2exe.php) ... nástroj na kompilaci balíčků a knihoven do spustitelného souboru  
`cpan -i Nagios::NRPE::Packet` ... stáhne a nainstaluje modul Nagios::NRPE::Packet  
`PERL_MM_USE_DEFAULT=1 cpan -fi PAR::Packer` ... stáhne a nainstaluje modul PAR::Packer bez dotazování na závislosti  
`PERL_MM_USE_DEFAULT=1 perl -MCPAN -e 'install PAR::Packer'` ... jiná alternativa instalace CPAN modulu bez dotazování  

## One liners - jednořádkové skripty

`cat last-1.xml | perl -MHTML::Entities -lne 'print decode_entities($_)'` ... dekóduje HTML kódování (ampersandové kódování `&xxx;`)

`echo "12/11/2016 00:53:24"|perl -MTime::Local -lne'my ($a,$b,$c,$d,$e,$f)=split(/[\s\/:]+/, $_);my $time = timelocal($f,$e,$d,$a,$b-1,$c); print "$time";'`

## Proměnné

$A=1;  

`$B="15kg" * "2ks";` ... vynásobí 15*2  
`$C=<<END;`  
a  
b  
`END` ... víceřádek  
`$_` ... poslední výsledek, či obsah proměnné, se kterou se pracovalo  
`@POLE=("a","b","c");` ... definice pole  
`@CISLA=(1 .. 10);` ... pole čísel 1 až 10  

`@ARGV` ... proměnné z řádku  
`$POLE[0],$POLE[-1];` ... první prvek pole (a), poslední prvek pole (c)  
`@POLE2D=([1,2,3],[3,4,5],[7,8,9]);` ... 2D pole  
`print $POLE2D[1][1];` ... vypíše 2. prvek 2. pole, stejně jako $POLE2D[1]->[1]  
`$refNA2Dpole=[ ["a","b","c"],["d","e","f"] ]` ... reference na 2D pole  
`$refNA2Dpole->[0][0]` ... vrátí a a je to stejné jako $refNA2Dpole->[0]->[0]  
`%HASH=('A',"prvekA",'B',"prvekB");` ... definice hashe - pole, kde indexy mají názvy  
`%HASH=('A'=>"prvekA",'B'=>"prvekB");`  
`$HASH{'A'};` ... prvek A z hashe HASH (prvekA), stejně jako $HASH->{'A'}  
`defined($PROMENNA)` ... vrátí 1/0 podle toho, zda je proměnná definovaná/je typu undef  

`\@POLE` ... vrátí adresu paměti, na které se nachází pole  
`\@POLE->[0]` ... první prvek pole  

## Operátory

Numerické:  
`$i=1;` ... přiřazení;
`$i++;` ... $i=$i+1;  
`$i--;` ... $i=$i-1;  
`$i+=10;` ... $i=$i+10;  

`$i-=10;` ... $i=$i-10;  
`$i=$i**3;` ... $i=$i*$i*$i;  

Numerické (porovnání)  

`<`, `>` - menší než, větší než  
`<=`, `>=` - menší nebo rovno, větší nebo rovno  
==, != - rovno, nerovno  

Řetězce (porovnání)  

`=` ... přiřazení hodnoty  
`.=` ... přidání hodnoty na konec řetězce  
lt, gt - menší než, větší než  
le, ge - menší nebo shodné, větší nebo shodné  
eq, ne - shodné, neshodné  
$I=~/aaa/; vrací 0, pokud nenajde aaa v $I  
$I=~/aaa/gsi; vrací celé číslo rovnající se počtu výskytů znaku v řetězci - jednom řádku - ignorují se velikosti písmen  

Řetězce:  

. - složení řetězců  
x - opakování řetězců;  
`=` ... přiřazení  
`$S =~ m/^-/` ... otestuje [regulární výraz](http://perldoc.perl.org/perlre.html) na řetězci $S  
`$S=~s /a/b/s;` ... nahradí v řetězci $S a za b, $S bere jako jeden řádek (s), pokud nic nenahradí, vrací 0  
`$S=~s /a/b/im;` ... nahradí všechna a a A za b (i - ignoruje velikost), bere řetězec jako více řádků (m)  
$S=~tr/seznam výrazů/nahrazované výrazy/cd - zamění seznam výrazů za seznam výrazů - d - když nenajde ekvivalent, vymaže výraz  
`$date =~ m/(..)\/(..)\/(....)/; $newdate = "$3,$2,$1";` ... uložení částí regulárního výrazu do proměnné  
`$multiline_string=~ /(začátek bloku.*?)konec bloku/s;` ... víceřádkový řetězec s ohraničením  

& - bitové AND  
| - bitové OR  
&& - logické AND  
| | - logické OR  
|  --- |

`(-M file > 30)` ... vrátí, zda je soubor starší 30 dní  
`(-f file)` ... vrátí, zda je cesta soubor ([dokumentace](http://www.cs.cf.ac.uk/Dave/PERL/node69.html))  

## Cykly, podmínky, vlastní funkce a knihovny

for ($i=1;$i<=10;$i++) { print "$i \n"; }  

for (@seznam) { příkazy }  
for (keys %nejaky_hash) { zpracuj_aktualni_klic }  
`foreach (@seznam) { print $_; }` ... pro každý prvek z pole se provede výpis hodnoty  
`foreach $I (%HASH) { print $I; }` ... pro každý prvek z hashe se provede výpis hodnoty  
`print "AHOJ" while ($AHOJ eq "ahoj");` ... provádí se příkaz, dokud platí podmínka  
`$i=-1; while ($i!=0) { $i=<STDIN>; }` ... když se $i různí od jedné, čte z klávesnice (standardního vstupu) (provádí se cyklus, dokud platí podmínka)  
`$i=-1; until ($i==0) { $i=<STDIN>; }` ... čte z klávesnice, dokud $i nebude rovno 0 (provádí se cyklus, pokud neplatí podmínka)  

`print "Ahoj" if ($AHOJ==1);` ... provede příkaz print, pokud je splněna podmínka  
if ($i<10) { print "$i je menší než deset"; }  
 elsif ($i==10) { print "$i je rovno deseti"; }  
 else { print "$i je větší než deset"; }  
`if (-e FILE)` ... jestli existuje soubor  
`perldoc -f "-f"` ... všechny souborové operátory  
`printf ("%s\n", (1>0) ? ("Je hezky") : ("Prší") );` ... jiný typ podmínky  
`(1 < 0) || print ("chyba")` ... jiný typ podmínky  
`(0 < 1) || print ("to sedí")` ... jiný typ podmínky  

`next;` ... skočí na konec podmínky while, until, for  
`last;` ... poslední příkaz v cyklu - okamžitě ukončí cyklus  
`continue;` ... rozdělí cyklus na části, které se zvlášť vykonají při redo a next  

`redo;` ... znovu začne provádět aktuální cyklus (bez ověření podmínky)  
`last;` ... ukončí cyklus  
`sub FUNKCE [(prototyp)] { print @_; $_; }` ... definice vlastní funkce (podmodulu) FUNKCE - argumenty funkce jsou $_, funkce se pak vyvolá takto: `&FUNKCE(1,2,3)`; vrátí seznam parametrů  
`&FUNKCE (a, b, c)` ... volání funkce  
`return [hodnota];` ... vrátí hodnotu  
`use jméno_modulu [[verze]seznam]` ... použití modulu, knihovny  

## Práce s poli

`grep { $_ > 4 } (1,2,3,4,5,6,7,8)` ... vrátí pole obsahující čísla větší než 4 (podpole původního)  

`@POLE=qw(1 2 3)` ... do pole přiřadí prvky '1' '2' '3'; mezera oddělující slova je jednodušší způsob než dávání prvků do uvozovek  
`@nadruhoy = map {$_ * $_} @cisla;` ... každé číslo v poli umocní na druhou a vytvoří druhé pole  
`my %zaplatil = map {$_ => 1} @lide;` ... vytvoří asociativní pole z normálního pole, každý prvek z pole bude klíč s hodnotou 1  
`print map { $_ =~ /a/ ? ($_) : () } ("ahoj","Ahoj","AHOJ");` ... vypíše z pole všechna slova, co mají v sobě malé a  
`push(@POLE,'novy prvek')` ... přidá na konec pole prvek "nový prvek"  
`pop(@POLE)` ... vrátí poslední prvek z pole a smaže ho z pole  
scalar @POLE; - vrátí počet prvků pole POLE  
`shift(@POLE)` ... vrátí první prvek z pole a vyjme jej z pole  
`unshift(@POLE,"a")` ... vloží prvek "a" na první místo pole  
`splice(@POLE, 2, 2, (7,8,9))` ... za 2. prvkem smaže 2 prvky z pole a nahradí je 3 prvky, výsledek (1,2,7,8,9,5)  
`@POLE2=sort (@POLE);` ... setřídí pole @POLE a přiřadí ho do pole @POLE2 ([dokumentace funkce sort](http://perldoc.perl.org/functions/sort.html))  
`@POLE2=sort { $a <=> $b } 0 .. 50;` ... numerické třídění  
`@POLE2=sort { lc($b) cmp lc($a) } @POLE;` ... setřídí pole reverzně abecedně  
`@POLE2=sort funkce keys %HASH` ... setřídí hodnoty hashe podle funkce funkce  
`@INDEXY=sort { $POLE[$a] cmp $POLE[$b] } 0 .. ((scalar @POLE)-1);` ... vrátí indexy setříděného pole alfanumericky  

## Práce s hashi (asociativními poli)

`delete $HASH{'A'};` ... smaže prvek A hashe HASH  
`exists $HASH{'A'};` ... zkontroluje, jestli se klíč A nachází v hashi HASH  

`keys %HASH;` ... vrátí seznam indexů seznamového hashe HASH, u skalárního hashe počet prvků  
`values %HASH;` ... vrátí seznam všech hodnot hashe HASH  
`each(%HASH);` ... vrátí dvojici dalšího záznamu z hashe ($KLIC,$ZAZNAM)  

## Práce s řetězci

`chomp $I` ... změní řetězec $I - smaže nový řádek na konci řetězce, vrátí počet změn  
`chomp @I` ... smaže konce řádků v seznamu, vrátí počet změn  
`chop $i` ... odstraní poslední znak v řetězci, vrátí počet změn  

`chop @i` ... odstraní poslední znak v každém prvku pole, vrátí počet změn  
`crypt("mypassword","Bz");` ... zahashuje text mypassword pomocí základu Bz  
`lc $A;` ... vrací výraz s malými písmeny  
`lcfirst $A;` ... vrací výraz s prvním malým písmenem  
`length "afsdfasdf";` ... délka výrazu v bajtech  
`uc($A);` ... vrací výraz s velkými písmeny  
`ucfirst("fasdf");` ... vrací výraz s prvním velkým písmenem  
`$a=$b.$c` ... spojí řetězce $b a $c  
print "x" x 50, "\n"; zopakuje řetězec "x" 50krát a udělá nový řádek  

`ord $A` ... napíše ASCII kód prvního písmene řetězce  
`chr $cislo` ... vypíše znak, jehož ASCII kód je číslo  
index(text,hledany_retezec); napíše index, kterým písmenem začíná hledany_retezec v zadaném textu. -1 = nenašel  
index(text,hledany_retezec,pocatek_hledani); napíše index, kterým písmenem začíná hledany_retezec v zadaném textu, začíná hledat na znaku pocatek_hledani  
rindex(text,hledany_retezec); napíše index, kterým písmenem začíná hledany_retezec v zadaném textu. Hledá zprava, čili poslední výskyt  
rindex(text,hledany_retezec,pocatek_hledani); napíše index, kterým písmenem začíná hledany_retezec v zadaném textu, začíná hledat na znaku pocatek_hledani. Hledá zprava, čili poslední výskyt  
split [vzorek[,výraz[,limit]]]; - rozdělí výraz podle zadaného vzorku, pokud je zadán limit, dělí ho na tento maximální počet polí  

`@kluci = split(/:/, "Honza:Petr:David");` ... rozdělí řetězec a jednotlivé položky dá do pole @kluci  
`substr(text,index_pocatku)` ... vypíše část textu text od písmene s indexem index_pocatku. Pokud je index_pocatku záporný, bere se počet znaků od konce textu  
`substr(text,index_pocatku,delka)` ... vypíše část textu text od písmene s indexem index_pocatku o délce delka znaků. Pokud je index_pocatku záporný, bere se počet znaků od konce textu. Pokud je delka záporná, bere se délka do konce textu a neukáže se posledních delka znaků  

## Práce s čísly

abs výraz; - vrací absolutní hodnotu výrazu  
atan2 y,x; - vrací arkus tangens y/x v rozsahu od -pi do pi  
cos výraz; - vrací kosinus výrazu (zadávaného v radiánech)  

exp výraz; - vrací e umocněné na výraz  
int výraz; - vrací celočíselnou část výrazu  
log výraz; - vrací přirozený logaritmus (základ = e) výrazu  
rand [výraz]; - vrací náhodné desetinné číslo z intervalu <0;výraz), pokud není výraz zadán, nahradí ho 1  
sin výraz; - vrací sinus výrazu (zadávaného v radiánech)  
sqrt výraz; - vrací druhou odmocninu výrazu  

srand výraz; - nastavuje výchozí hodnotu pro rand  
chr výraz; - vrací znak o ASCII hodnotě výrazu  
hex výraz; - převádí hexadecimální výraz na desítkovou hodnotu  

## Čas

`time;` ... vrací UNIXový čas, počet sekund od 1.1.1970 0:00  

`@timeData = localtime(time);` ... vrátí pole (minuta hodina den měsíc rok-1900 den_v_týdnu den_v_roce)  
gmtime výraz; - konvertuje unixový čas na „lidský“; ve skalárním kontextu vrací čas v plném tvaru (den v týdnu, měsíc, den v měsíci, čas, rok), v seznamovém kontextu vrací tyto hodnoty rozložené (vteřina, minuta, hodina, den, měsíc, rok, den v týdnu, den v roce, letní čas), měsíce začínají 0 - leden a dny v týdnu 0 - neděle  

## Vstup/výstup

`print "Ahoj\n";` ... tisk do výchozího výstupu  
`print STDOUT "Jak se máš\n","Dobře",$OTAZNIK;` ... tisk do výstupu STDOUT  
`printf ("Dobrý%4s, jak %s máš? Jsou %x hodiny a %f minut.\n","den","se",4,0.33);` ... formátovaný tisk ([dokumentace](http://perldoc.perl.org/functions/sprintf.html))  
print "1 + 2 = ", 1+2, ", proměnná A = \"", $A, "\"\n";  

`open SOUBOR,"soubor.fil";` ... otevře soubor soubor.fil pro čtení  
`open SOUBOR,">soubor.fil";` ... otevře soubor soubor.fil pro zápis, neexistuje-li, vytvoří jej  
`open SOUBOR,">>soubor.fil";` ... otevře soubor soubor.fil pro přidávání na konec  

`open SOUBOR,"+<soubor.fil";` ... otevře soubor soubor.fil pro čtení i zápis  
`open SOUBOR,"+>soubor.fil";` ... smaže obsah starého souboru soubor.fil a otevře jej pro čtení i zápis, nebo jej vytvoří  

`$VSTUP=<>;` nebo `$VSTUP=<STDIN>;` ... načtení jednoho řádku ze standardního vstupu (klávesnice) do proměnné $VSTUP  
`$VSTUP=<SOUBOR>` ... načte proměnnou - jeden řádek ze souboru  
`$VSTUP=readline(*SOUBOR);` ... jiná možnost načtení řádku ze vstupu  
`@file=<SOUBOR>;` ... načte celý soubor  
`print $file;` ... vypíše celý soubor  
`print SOUBOR "asfda"` ... zapíše do souboru  
`eof(SOUBOR)` ... test, zda je už konec souboru  
`($dev,$ino,$mode,$nlink,$uid,$gid,$rdev,$size,$atime,$mtime,$ctime,$blksize,$blocks)= stat(file)` ... vrátí pole s informacemi o souboru (inode, čas modifikace, velikost...) ([příklad](http://stackoverflow.com/questions/509576/how-do-i-get-a-files-last-modified-time-in-perl))  

`close SOUBOR;` ... zavře soubor  
Jiný způsob načtení vstupu z příkazu:

```perl
open(PS,"ps -e -o pid,stime,args |") || die "Chyba: $!\n"; 
while ( <PS> ) { print $_ } 
```

Způsob, jak do příkazu přesměrovat vstup:

```perl
open(MAIL, "| /bin/mailx -s test user\@localhost ") || die "Chyba: $!\n";
print MAIL "Ahoj";
```

## Soubory/adresáře

[chmod](http://perldoc.perl.org/functions/chmod.html) ... změna práv k souboru  
[IO::Uncompress::Unzip](http://stackoverflow.com/questions/16288977/perl-reading-zip-files-with-iouncompressanyuncompress) ... unzip  
[-x -e -d -f](http://perldoc.perl.org/functions/-X.html) ... zjistí, zda je soubor spustitelný, existuje, je to adresář, soubor atd.  

## Ostatní

`$ENV{'PATH'}` ... hodnota proměnné PATH z shellu  
`$ARGV[0]` ... první hodnota argumentu z volání funkce  
`system("ls -l /"); = system("ls","-l","/");` ... spustí příkaz ls v operačním systému, vrátí return code do proměnné $?  
``$VYSTUP=`command arg1 arg2`;`` ... jiný způsob spuštění příkazu, výstup vrátí do proměnné $VYSTUP  
``@VYSTUP=`ls -l / 2>&1`;`` ... spustí příkaz, výstup i chyby se uloží do pole  
`open(PS,"ps -ef |"); while ( <PS> ) { }` ... spustí program, výstup jde do perlového skriptu  
exec("cp", "*", "/"); spustí program příkaz "cp * /" a ukončí program (pokud program existuje)  
`sleep 60;` ... počká 60 sekund  

## Moduly

`use lib 'directory';` ... přidá cestu do @INC, kde hledá knihovny  
`PERL5LIB=$PERL5LIB:.` ... přidá cestu do @INC, kde perl hledá knihovny  
[Filesys::Diskspace](http://search.cpan.org/~ftassin/Filesys-DiskSpace-0.05/lib/Filesys/DiskSpace.pm) a [použití](http://www.cyberciti.biz/tips/howto-write-perl-script-to-monitor-disk-space.html)  
[IO::Socket](io-socket.html) ... modul pro TCP/IP komunikaci  

[Parallel::ForkManager](parallel-forkmanager.html) ... paralelní zpracování  
[Term::ANSIColor](term-ansicolor.html) ... barevný výstup na konzolu  
[Proc-ProcessTable](http://search.cpan.org/~durist/Proc-ProcessTable/) ... práce s procesy pod Unixy - je potřeba kompilace systémové knihovny  
[Sys-Filesystem](http://search.cpan.org/~rehsack/Sys-Filesystem/) ... prohlížení parametrů filesystemu  
[Sys-Df](http://search.cpan.org/~iguthrie/Filesys-Df/) ... přístup ke statistikám filesystemu - kapacita, využití atd. - je potřeba kompilace systémové knihovny  
[WWW::Mechanize FAQ](http://search.cpan.org/dist/WWW-Mechanize/lib/WWW/Mechanize/FAQ.pod) ... nástroj na získávání WWW obsahu, práce s formuláři atd. [jednoduchý příklad na zobrazování názvů polí z formuláře](http://stackoverflow.com/questions/16701287/perl-mechanize-print-html-form-names)  
[WWW::Mechanize](http://search.cpan.org/~ether/WWW-Mechanize-1.73/lib/WWW/Mechanize.pm) a [příklady pro začátečníky](http://stackoverflow.com/questions/4241129/tiny-runable-wwwmechanize-examples-for-the-beginner)  
[Excel::Writer::XLSX](http://perlmaven.com/create-an-excel-file-with-perl)  
[DBD::WMI](http://search.cpan.org/dist/DBD-WMI/lib/DBD/WMI.pm) - přistupování k Windows objektům pomocí Windows Query Language.  
[Pod](http://perldoc.perl.org/perlpod.html) - Perl Old Documentation, [POD in 5 minutes](http://www.perlmonks.org/?node_id=252477)  
[Smart::Comments](http://search.cpan.org/~neilb/Smart-Comments-1.06/lib/Smart/Comments.pm) ... chytré komentáře pro debugování, zobrazí třeba proměnné, progress bar atd.  
[HTML::Entities](https://metacpan.org/pod/HTML::Entities) ... práce s HTML kódováním a dekódování (&eacute; např.)  
`Win32::Console::ANSI` ... umožní používání Term::ANSIColor na Windows  
[Win32::OLE](http://search.cpan.org/~jdb/Win32-OLE-0.1709/lib/Win32/OLE.pm) ... umožňuje pod Windows používat OLE (Object Linking and Embedding)  
`use feature qw(switch)` ... umožní užití funkce: given ($A) { when(1) {} default {} } - náhrada neexistující podmínky case  
