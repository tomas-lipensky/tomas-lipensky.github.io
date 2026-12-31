---
title: Python / Jython
---

Jython je implementace Pythonu, celá napsaná v Javě.

## Externí odkazy

[Učíme se programovat v jazyce Python](http://howto.py.cz/index.htm)  
[Python a Qt 1 (Úvod)](http://www.abclinuxu.cz/clanky/programovani/python-a-pyqt-1-uvod) na ABCLinuxu  
[Python a PyQt - 2 (podmínky, cykly, tlačítka)](http://www.abclinuxu.cz/clanky/programovani/python-a-pyqt-2-podminky-cykly-tlacitka) na ABCLinuxu  

[Python a Qt 3](http://www.abclinuxu.cz/clanky/programovani/python-a-pyqt-3) na ABCLinuxu  
[Standardní knihovna pro Python](http://www.abclinuxu.cz/serialy/standardni-knihovna-pro-python) - odkazy na následující díly seriálu  
[1 - builtins 1](http://www.abclinuxu.cz/clanky/programovani/standardni-knihovna-pro-python-1-builtins-1)  
[2 - builtins 1](http://www.abclinuxu.cz/clanky/programovani/standardni-knihovna-pro-python-2-builtins-2)  
[3 - builtins 1](http://www.abclinuxu.cz/clanky/programovani/standardni-knihovna-pro-python-3-builtins-3)  
[4 - builtins 1](http://www.abclinuxu.cz/clanky/programovani/standardni-knihovna-pro-python-4-builtins-4)  
[5 - řetězce 1](http://www.abclinuxu.cz/clanky/programovani/standardni-knihovna-pro-python-5-retezce-1)  

[6 - řetězce 2](http://www.abclinuxu.cz/clanky/programovani/standardni-knihovna-pro-python-6-retezce-2)  
[7 - řetězce 3](http://www.abclinuxu.cz/clanky/programovani/standardni-knihovna-pro-python-7-retezce-3)  
[8 - Regulární výrazy](http://www.abclinuxu.cz/clanky/programovani/standardni-knihovna-pro-python-8-regularni-vyrazy-1)  
[py.cz](http://py.cz/) - Český informační rozcestník  
[Jython na IBM](http://publib.boulder.ibm.com/infocenter/wsdoc400/v6r0/index.jsp?topic=/com.ibm.websphere.iseries.doc/info/ae/ae/rxml_commandline.html)  
[Kniha Učebnice jazyka Python](http://www.root.cz/knihy/ucebnice-jazyka-python/)  
[Kniha Dive into Python](http://www.root.cz/knihy/dive-into-python/)  

[Kniha Think Python](http://www.root.cz/knihy/think-python/)  
[Kniha Ponořme se do Pythonu 3](http://www.root.cz/knihy/ponorme-se-do-pythonu-3/)  
[Prima seriál o Pythonu na sallyx.org](http://www.sallyx.org/sally/python/)  

[WebSphere Application Server](../was/was.html) Jython příkazy  
[Quickly](http://wiki.ubuntu.com/quickly) - vývojový nástroj na jednoduchou a rychlou tvorbu grafického prostředí GTK pro Python  

### Příkazy

`python` ... spustí interaktivní překladač  
`python -c 'print "Ahoj"'` ... spustí příkaz  
`python soubor.py` ... spustí soubor v Pythonu  
`pydoc string` ... popis knihovny string  
`pydoc -p 82` ... spustí HTTP server na portu 82 s nápovědou k Pythonu  
`jython` ... spustí interaktivní překladač Jythonu  
`echo 'toydi deified idiot' | python -c "print raw_input()[::-1]"`

### Virtuální prostředí + instalace doplňku mitmproxy pro VP

`sudo yum install python-virtualenv`  
`virtualenv -p /usr/local/bin/python2.7 ~/Desktop/mitmproxy`  
`cd ~/Desktop/mitmproxy`  
`. bin/activate`  
`python -m venv ADRESAR` ... vytvoří virtuální prostředí my_project_env  
`source ADRESAR/bin/activate` ... aktivuje virtuální prostředí  
`pip install mitmproxy` ... nainstaluje balíček mitmproxy - buď globálně, nebo do aktivovaného virtuálního prostředí  
`python3 -m pip install -r requirements.txt` ... instalace z **requirements.txt** souboru  
`python3.12 -m pip install --user ddgs==1.2` ... jiný způsob instalace balíčku, jen pro daného uživatele  
`pipx install pycowsay` ... nainstaluje knihovnu lokálně pro daného uživatele (nemusí se používat venv, [pipx](https://github.com/pypa/pipx))  
`pipx list` ... seznam nainstalovaných knihoven  
`pipx run skript parametry` ... spustí Python aplikaci s parametry a nainstalovanými knihovnami  
[uv](https://pypi.org/project/uv/) ... jeden nástroj na nahrazení pip, poetry, pyenv, twine, virtualenv  

### Moduly

Moduly se dají stáhnout z [PyPI](https://pypi.org/) nebo například z GitHubu.

[boto3](https://pypi.org/project/boto3/) ... AWS SDK  

### Proměnné a práce s nimi

`isinstance(PROMENNA, str)` ... vrátí True/False podle toho, zda je PROMENNA typu string. Typy proměnných: int, long, long, complex,
str, unicode, list, tuple, type(object)  
`global x` ... definování globální proměnné (definované i z funkcí atd.)  
`type(AAA)` ... vrátí typ proměnné AAA, například &lt;type 'int'&gt;  
`del a[2:]` ... smaže všechny prvky od druhého prvku seznamu  
`del (AAA)` ... smaže (oddefinuje) proměnnou AAA  
`_` ... předchozí proměnná  
`AAA is 1` ... vrátí True, pokud je AAA číslo  
`AAA is not []` ... vrátí True, pokud AAA není pole s nulovým počtem prvků  

#### Řetězec

`TEXT = "ahoj %20s" % 'Franto' + ' jak se mas'` ... definice proměnné, doplní text (či proměnnou) do 20 znaků za procentem  
`TEXT1,TEXT2="Ahoj, mam %1.2f \"penez\" na %i lizatka" % (1.2,2) ,"Cau %2i lidi" % 2` ... definice dvou řetězců naráz  
`TEXT[1]` ... druhé písmeno řetězce  
`TEXT[-1]` ... poslední písmeno řetězce  
`TEXT[1:3]` ... druhé až čtvrté písmeno  
`TEXT[1:]` ... druhé až poslední písmeno  

`TEXT[:-2]` ... napíše celý řetězec kromě posledních dvou písmen  
`TEXT = """ "Ahoj" rekla.`  
`"Ahoj" odpovedel """` ... uvnitr trojitych uvozovek (slozenych i jednoduchych, se mohou vyskytovat uvozovky i konce radku  
`TEXT=r'ahoj\n'` ... \n se nepřeloží jako nový řádek  
`UNICODE=u'ahoj\u0020cau'` ... řetězec Unicode  
`TEXT="Ahoj %(jmeno)s, uz jsme %(poradi)i"%zaznam` ... vloží záznamy ze slovníku (hashe)  
`TEXT2 = TEXT + " pane"` ... spojí řetězce, pokud se jedná o řetězce  
`TEXT3 = TEXT * 3` ... znásobí (zopakuje) text třikrát za sebou  
`TEXT="Jmeno %10s, vek %-5d, vaha %f" % ("Tomas", 30, 75.3)` ... formátování řetězce, Tomáš na 10 znaků, zarovná zprava, 30 na 5 znaků, zarovná zleva  

`TEXT1 > TEXT1` ... vyhodnocení uspořádání textu  
`TEXT1 < TEXT1` ... vyhodnocení uspořádání textu  
`TEXT1 == TEXT2` ... shodnost textu  
`'a' not in TEXT` ... vyhodnocení, zda není písmeno „a“ obsaženo v řetězci  
`len('ahoj')` ... délka řetězce  
`str(32)` ... převede na řetězec  
`repr(32)` ... převede na řetězec pro vývojáře (uzavřený v uvozovkách)  
`u"á".encode('utf-8')` ... překóduje Unicode do UTF-8  

`TTEXT=str([1, 2, "text"])+TEXT` ... převede seznam na text a sloučí jej s proměnnou TEXT  
`string.upper("ahoj")` ... převede na velká písmena AHOJ  
`string.capitalize("ahoj")` ... převede na první velké písmeno Ahoj  
`string.capwords("ahoj pane")` ... první písmena budou velká: Ahoj Pane  
`string.center("Ahoj")` ... zarovná text na prostředek řádku  
`string.rjust("text", 10)` ... zarovná text zprava tak, aby měl 10 znaků  
`string.ljust("text", 10)` ... zarovná text zleva tak, aby měl 10 znaků  
`string.zfill('-2',5)` ... doplní číslo nulami na 5 pozic  
`TEXT.split()` ... rozdělí řetězec na pole, oddělovačem je mezera  
`TEXT.split("\n")` ... rozdělí řetězec na pole, oddělovačem je nový řádek  

`TEXT.rstrip()` ... odstraní windowsový znak „\r“  
`TEXT.strip()` ... ořízne prázdné znaky ze začátku i konce textu  
`TEXT.find("podtext")` ... najde pozici výskytu řetězce podtext v řetězci TEXT, jinak -1  
`TEXT.startswith("aaa")` ... vrátí True, pokud řetězec TEXT začíná řetězcem „aaa“  
`ord('a')` ... vypíše ASCII číslo znaku a  
`chr(65)` ... vypíše znak s ASCII kódem 65  
`"AHOJ".lower()` ... převede na malá písmena „ahoj“  

#### Pole (seznam, array)

`a=[1,2,3,'ctyri']` ... definice pole  
`a[2:]=[]` ... odstraní se 2. až poslední prvek pole  
`a[0:5]=1` ... prvních 5 prvků se nahradí prvkem 1  
`a[:0]=2` ... přidá 2 na začátek seznamu  
`a[-1]` ... poslední prvek pole  
`a[:]` ... celý seznam  
`"aa" in B` ... vrátí True, pokud je „aa“ prvkem seznamu  
`range(65, 71)` ... vytvoří pole s čísly 65–71  
`filter(funkce, pole)` ... výstupem jsou prvky pole, které po dosazení do funkce vrátí True ([dokumentace](http://docs.python.org/library/functions.html#filter))  

`map(abs, range(0,5))` ... vrátí pole, sestávající z návratových hodnot funkce abs z pole range(0,5)  
`reduce(funkce, seznam)` ... na dvojici ze seznamu aplikuje funkci. Na výsledek a další prvek aplikuje funkci  
`[ x*x for x in range(4) ]` ... vrátí seznam druhých mocnin čísel 0–3  
`[ x*x for x in range(4) if x > 2 ]` ... vrátí seznam druhých mocnin čísel 0–3, pokud jsou větší než 2  
`1 in a` ... vyhodnotí, zda je 1 obsažena v poli a  
`b=list("Ahoj")` ... převede řetězec na pole  
`a+b` ... sloučí pole a a b  
`a.append(6)` ... přidá 6 na konec pole  
`a.count('b')` ... spočítá počet výskytů „b“  

`a.extend([1,2,3,4])` ... (totéž jako a[len(a):]=[1,2,3,4]) přidá na konec pole další prvky  
`a.index(3)` ... napíše, který index pole obsahuje číslo 3  
`a.index('a')` ... napíše, který index pole obsahuje písmeno a  
`a.insert(1, 'b')` ... přidá na 2. pozici prvek „b“  
`a.pop(2)` ... odebere 2. prvek v poli a vrátí jej jako výstup. Pokud není argument, vrátí poslední  
`a.remove(1)` ... odebere ze seznamu první výskyt 1  
`a.reverse()` ... přehodí pořadí prvků pole  
`a.sort()` ... setřídí pole  

#### Slovník (asociativní pole, hash)

`HASH={}` ... definice prázdného slovníku  
`CLOVEK={'jmeno': 'Tomas','vek': 30}` ... definice slovníku  
`print CLOVEK['jmeno']` ... výpis prvku ze slovníku  
`CLOVEK['pohlavi']="muz"` ... nový prvek  
`keys()` ... vrátí všechny klíče slovníku  
`has_key(x)` ... vrátí pravdu/nepravdu, pokud je x klíčem slovníku  

#### Číslo

`CISLO = 7 / 2` ... celočíselné dělení  
`CISLE = 7 % 2` ... modulo po celočíselném dělení  
`CISLO= 3.13**2` ... 3.13 na druhou  
`a += 1` ... stejně jako a = a + 1  
`a < b <= 3` ... řetězení podmínek  
`int(3.14)` ... převede text (číslo) na celočíselnou hodnotu  

`float(2)` ... převede číslo na reálné číslo  
`hex(100)` ... převede číslo do šestnáctkové soustavy  
`abs(-5)` ... absolutní hodnota  
`sqrt(4)` ... odmocnina  
`pow(2,3)` ... (power) třetí mocnina čísla 2  
`max(1,2,3,4,5)` ... maximum  
`min(1,2,3,4,5)` ... minimum  
`round(3.1444,2)` ... zaokrouhlení na dvě desetinná místa  

#### Logické proměnné

`not ( 1 == 1 )` ... negace => false  
`1 == 1` ... rovnost = True  
`1 > 2` ... větší než = False  
`2 < 1` ... menší než  
`1 != 1` ... nerovno  
`2 >= 1` ... větší nebo rovno  

`2 <= 1` ... menší nebo rovno  
`1 == 2 or 1 < 2` ... nebo  
`1 == 2 and 1 < 2` ... a  
`bool(1)` ... převede na True  

### Podmínky, cykly a funkce try

`pass` ... prázdné tělo pro if/while/for, např. pro testovací účely  

`break` ... skočí na konec smyčky (např. while či for)  
`continue` ... skočí na začátek smyčky  

Podmíněné provedení příkazu:  
Jednoduchá prázdná podmínka – splněná vždy, nic se neprovede:

```python
if True:
 pass
```

Dvojitá podmínka:

```python
if (a < 10):
 příkazy
else:
 příkazy
```

Trojitá podmínka:

```python
if VYRAZ:
 příkazy
elif VYRAZ2:
 příkazy
else:
 příkazy
```

Cyklus while:

```python
while VYRAZ:
    příkazy
```

Cyklus while-else: dokud je splněna podmínka, provádí se příkazy1, poté příkazy2:

```python
while VYRAZ:
    příkazy1
else:
    příkazy2
```

Cyklus for přiřadí postupně do proměnné i jednotlivé prvky pole:

```python
For i in pole:
    příkazy
```

`for i in range(5)` ... provede kroky pro 0, 1, 2, 3, 4  

Cyklus for-else přiřadí postupně do proměnné i jednotlivé prvky pole a provede s nimi příkazy1, poté příkazy2:

```python
for i in pole:
    příkazy1
else:
    příkazy2
```

Try-except – provede příkazy1; pokud se z jakéhokoli důvodu nepodaří, neukončí program, ale provede příkazy2. Nepovinný blok finally bude proveden v každém případě. Slouží například ke korektnímu uzavření otevřených prostředků.

```python
try:
    příkazy1
except:
    příkazy2
finally:
    příkazy3
```

`except ValueError:` ... když nastane chyba hodnoty  

`except NameError:` ... když nastane chyba názvu proměnné  
`except ZeroDivisionError:` ... když dojde k dělení nulou  
`except (ValueError, IOError):` ... když nastane chyba hodnoty nebo vstupu  
`except (TypeError, RuntimeError):` ... když je chybný typ proměnné nebo chyba za běhu  
`raise NameError, "Informace k výjimce"` ... vyvolání výjimky daného typu  

Vlastní výjimky:

```python
class MyError(Exception):
  def __init__(self), value):
    self.value = value
  def __str__(self):
    return 'self.value'
try:
  raise MyError(2*2)
except MyError, e:
   print "Výjimka MyError s hodnotou: ", e.value
```

### Základní příkazy

`# komentar` ... komentář, buď na samostatném řádku, či za příkazem  
`print "Ahoj \t Nazdar"` ... tisk na obrazovku, \t je tabulátor  
`print "Ahoj %-10s, mam %d kluky." % "Ivane", 3` ... formátování tisku  
`print('Poslední pismeno "{}"'.format("pismeno"[-1]))` ... formátování, napíše poslední písmeno z textu  
`sys.stdout.write("Hello World!\n")` ... další tisk na obrazovku  
`type(PROMENNA)` ... napíše typ proměnné  
`TEXT=raw_input("Napis neco: ")` ... vstup z klávesnice  
`TEXT=input("Napis neco: ")` ... vstup z klávesnice  
`cislo=int(input("Napiš číslo: "))` ... vstup z klávesnice, převede na číslo  
`sys.exit (1)` ... ukončí program a vrátí hodnotu 1  

### Práce se soubory

`file2 = open (/home/a/b.txt, 'w')` ... otevře soubor pro zápis. Pokud existuje, přepíše jej  
`file2 = open (/home/a/b.txt, 'a')` ... otevře soubor pro zápis. Pokud existuje, zapisuje na konec souboru  
`file2.write("Ahoj\nCau")` ... zapíše do souboru dva řádky: Ahoj a Čau  
`file2.close()` ... zavře soubor  
`file = open (/home/a/a.txt, 'r')` ... otevře soubor /home/a/a.txt ke čtení  
`print file` ... napíše jméno souboru a jeho režim otevření  
`text = file.read()` ... přečte celý soubor  

`text = file.read(5)` ... přečte 5 znaků ze souboru  
`text = file.readline()` ... přečte řádek ze souboru  
`text = file.readlines()` ... přečte všechny zbývající řádky  
`for i in file:` ... přečte všechny řádky souboru  
`file.tell()` ... vrátí aktuální pozici v souboru  
`file.seek(3)` ... přejde na 3. znak v souboru  
`file.seek(-3,2)` ... přejde na 3. znak od konce souboru (druhý argument 2 = konec souboru, 0 = začátek souboru, 1 = aktuální pozice)  
`pickle.dump(x,file)` ... z balíčku pickle uloží datovou strukturu do souboru  
`pickle.load(file)` ... z balíčku pickle načte datovou strukturu ze souboru  

### Definice funkcí a importování funkcí z knihoven

`execfile('c:/temp/script/testFunctions.py')` ... spustí jiný Python skript  
`import [sys](http://docs.python.org/library/sys.html)` ... importuje knihovnu sys, která umožňuje přístup k některým proměnným interpretu Python  
`dir(sys)` ... vypíše funkce, proměnné atd. z importované knihovny sys  
`dir(**boiltin**)` ... vypíše vestavěné objekty, pokud byl importován **builtin**  
`sys.path.append('/cesta/ke/knihovnam')` ... přidá cestu ke knihovně  
`import [string](http://docs.python.org/library/string.html)` ... importuje funkce z knihovny string – viz sekce o řetězcích  

`import [os](http://docs.python.org/library/os.html)` ... knihovna umožňující využívat možnosti OS (proměnné prostředí atd.)  
`import [command](http://docs.python.org/library/commands.html)` ... knihovna pro práci s příkazovou řádkou  
`import [math](http://docs.python.org/library/math.html)` ... importování mátematických funkcí a konstant  
`import adresar.knihovna` ... importuje knihovna.py z podadresáře z cesty. Adresář musí obsahovat soubor `__init__.py` – i prázdný  

`from adresar.soubor1 import *` ... naimportuje ze souboru soubor1.py všechny funkce; nemusí se pak spouštět adresar.soubor1.funkce, ale jen funkce  
`from adresar import soubor` ... funkce se spouští soubor.funkce()  
`os.path.isfile("aaa.py")` ... vrátí true/false, pokud je aaa.py soubor  
`os.environ.get("PATH")` ... načte systémovou proměnnou PATH  
`import sys` ... knihovna umožňující přístup k některým proměnným interpretu Python ([dokumentace](http://docs.python.org/library/sys.html))  
`sys.getdefaultencoding()` ... získá výchozí kódování znaků  
`import java.lang.System as system` ... importuje funkce z knihovny java.lang.System a bude se na ně odkazovat jako na system (např. system.getProperty())  

import java.util as util  
import java.io as javaio  
`dir(string)` ... seznam funkcí v knihovně string  
`type(string.count)` ... napíše typ prvku (funkce) count z knihovny string  
`print string.find.__doc__` ... napíše popis funkce find z knihovny string  
`print string.find.__name__` ... vrátí jméno funkce  
`return` ... okamžitě ukončí funkci  
`return 0` ... ukončí funkci a vrátí 0  

Definice funkce: následují řádky funkce začínající minimálně jednou mezerou. Příkazy funkce jsou všechny řádky se stejným odsazením (doporučují se minimálně 4 mezery), parametr2 je nepovinný:

```python
def FUNKCE1 (parametr1, parametr2=0):
    """Dokumentační řetězec"""
    příkazy
```

`def FUNKCE2 (*parametry): for a in parametry: print a` ... definice funkce s variabilním počtem parametrů  
`def FUNKCE3 (**aspole): for i in aspole.keys(): print i, " : ", aspole[i]` ... definice funkce s asociativním polem  
`FUNKCE1(parametr1=1, parametr2=2)` ... volání funkce se jmény parametrů  
`print FUNKCE1.__doc__`
`FUNKCE2(1,3,5,6)` ... volání funkce  
`FUNKCE3(a="pismeno A", b="pismeno B")`  
`soucet = lambda a,b: a+b` ... definice „krátké“ neboli lambda funkce  

### Modul [sys](http://docs.python.org/library/sys.html)

`AAA=sys.argv[0]` ... první argument z volání programu  
`len(sys.argv)` ... počet argumentů  
`sys.platform` ... ukáže OS  
`sys.version` ... verze OS  
`sys.path` ... ukáže cesty  

### Modul [os](http://docs.python.org/library/os.html)

`os.path.exists("/bbb/aaa")` ... vrátí true, pokud soubor/adresář existuje  
`os.path.isfile('/a.txt')` ... vrátí true, pokud soubor existuje  
`os.environ.get('PATH')` ... vrátí obsah proměnné prostředí  

### Modul java.lang.System - jython

`system.getProperty('line.separator')` ... získá hodnotu proměnné line.separator  

### Modul java.io - jython

`propsfile = java.io.FileInputStream("./properties.conf")` ... vytvoří odkaz na soubor  

### Modul java.util - jython

`props = java.util.Properties()` ... definice proměnné prop jako javovského objektu s nastavením  
`props.load(propsfile)` ... načte soubor; dvojice typu A=B jsou uloženy jako objekty  
`print props.getProperty("A")` ... vypíše hodnotu A  

### Modul [re](http://docs.python.org/library/re.html)

Práce s regulárními výrazy  

### Modul [string](http://docs.python.org/library/string.html)

Práce s řetězci  

### Knihovna pexpect

`ssh = pexpect.spawn ('ssh -i /home/a/key user@server')` ... definice příkazu, odešle příkaz, čeká na odezvu  
`ssh.expect (['Password:','password:'])` ... pokud odezva obsahuje password nebo Password  
`ssh.sendline ('heslo')` ... odešle heslo  
`ssh.sendline ('uname -n')` ... odešle příkaz uname -n  
`ssh.interact()` ... přepne do interaktivního režimu  

### Knihovna time

`time.sleep(60)` ... počká 60 sekund  

## Grafika

```python
from gasp import *
begin_graphics()
Circle((200, 200), 60) ... Circle instance at (200, 200) with radius 60
Line((100, 400), (580, 200)) ... Line instance from (100, 400) to (590, 250)
Box((400, 350), 120, 100) ... Box instance at (400, 350) with width 120 and height 100
end_graphics()
```

## Třídy

```python
class Pes:
    "Popis třídy vyvolaný Dog.__doc__"
    rasa="kříženec"
    def __init__(self, stek):
        self.stek = stek
        return
    
    def stekni(self):
        print self.stek
        return

    def neznamy_clovek(self, pocet_steku):
        for i in range(pocet_steku):
            print self.stek
        return

fido = Pes("Haf haf\n")
fido.stekni()
print fido.rasa
fido.stek="Hau\n"
kolemjdouci=fido.neznamy_clovek
kolemjdouci(5)
```

Dědičnost:

```python
class Pes_vyje(Pes):
    def __init__(self,stek, vyti):
        Pes._init__.(self,stek)
        self.vyti=vyti

    def stekni(self):
        Pes.stekni(self)

    def zavyj(self):
        print self.vyti
        return 1
```

`isinstance(fido, Pes)` ... vrátí 1, pokud je fido instancí třídy Pes, a 0, když jí není  

### Google App Engine

Pro vývoj Pythonových aplikací pro Google App Engine je potřeba tvořit skripty v Pythonu 2.5. Ideální je tvořit koncept MVC (Model–View–Controller), jak je ukázáno níže. View je HTML vzor, Model je datová struktura a Controller je logika v Pythonu.
Aplikaci lze otestovat lokálně pomocí Pythonu 2.5. Pro vývoj se doporučuje [App Engine SDK](http://code.google.com/appengine/downloads.html) (Eclipse with plugins), který umožňuje nahrávání aplikací do Google Cloudu. Databáze jsou omezené na 1 000 řádků, takže existuje omezení počtu zhlédnutí aplikace za časovou jednotku.

mkdir -p ~/myapp/templates  
vi ~/myapp/[app.yaml](google-myapp/app.yaml)
vi ~/myapp/[myappDB.py](google-myapp/myappDB.py)
vi ~/myapp/[myapp.py](google-myapp/myapp.py)
vi ~/myapp/templates/[index.html](google-myapp/index.html)
vi ~/myapp/templates/[comment.html](google-myapp/comment.html)
vi ~/myapp/templates/[comments.html](google-myapp/comments.html)
