---
title: WEB - JavaScript
---

## JS servery

[node.js](https://cs.wikipedia.org/wiki/Node.js) ... serverový engine JavaScriptu  
`node main.js` ... spustí soubor JS, třeba console.log("ok")  

## npm

balíčkový manažer pro Node.js

[npm](https://npmjs.org/) config list ... výpis konfigurace  
`npm config get registry` ... nastavení registrů  
`npm login` ... připojení k repozitáři  
`npm config set registry https://artifactory.vodafone.com/artifactory/api/something/` ... konfigurace repozitáře  
npm login --registry=<https://npm.pkg.github.com>  
`npm whoami` ... zobrazí uživatele v repozitáři  
`npm whoami --registry=https://npm.pkg.github.com` ... v konkrétním repozitáři  
`npm install socket.io` ... nainstaluje knihovnu  

## Yarn

balíčkový manažer pro Node.js nad npm

`package.json` ... seznam balíčků k instalaci a skriptů  
`yarn.lock` ... zámek na verze npm balíčků  

[yarn global](https://classic.yarnpkg.com/lang/en/docs/cli/global/) dir ... globální nastavení  
`yarn global bin` ... kam bude yarn dávat symlinky balíčků  
`yarn bin` ... lokace bin souboru  
`yarn list` ... seznam nainstalovaných balíčků  

`yarn add react-native-cli` ... nainstaluje react-native-cli i se závislostmi  
`yarn install --update-checksums` ... provede instalaci balíčků i se závislostmi z definičního souboru package.json  
`yarn remove react-native-cli` ... odinstaluje balíček  

## Nástroje

[Storybook](https://storybook.js.org/) ... nástroj na vývoj izolovaných komponent stránek pro React, Vue a Angular  
[https://www.jslint.com](https://www.jslint.com) ... linter - kontroluje kód - hledá chyby v syntaxi i čistotě kódu  
[yui compressor](https://refresh-sf.com/yui) ... komprimuje kód, aby byl kratší  

## Knihovny

[jQuery](https://en.wikipedia.org/wiki/JQuery) ... knihovna s funkcemi pro manipulaci s DOM (Document Object Model), AJAXem, JSONem atd. Například měnění obsahu bloku HTML kódu  
[TableFilter](http://koalyptus.github.io/TableFilter/examples) ... filtry a efekty k HTML tabulkám  
[rGraph](https://www.rgraph.net/) ... generování grafů z textu JSON  
[chartjs](http://www.chartjs.org) ... další grafy  
[gojs](https://gojs.net/latest/samples/sankey.html) … diagramy JS

## Příklady JS

[JS projekty autora Peterise Kruminse](https://github.com/pkrumins)

## AJAX

[Článek o AJAXu na root.cz](http://www.root.cz/clanky/ajax/)  

## Proměnné a funkce nad proměnnými

`typeof promenna` ... vrátí typ proměnné, třeba "object"  

### Řetězce

`var text='aaa', (int)cislo;` ... definice nových proměnných  
`text.length` ... délka řetězce  
`strlen(text)` ... funkce délka řetězce  
`text.charAt(0)` ... první písmeno  
`text.search('a')` ... najde index prvního výskytu v textu  
[parseInt](https://developer.mozilla.org/en-US/docs/web/javascript/reference/global_objects/parseint)(test) ... vyparsuje číslo z textu  
`text.toUpperCase()` ... převede na velká písmena, podobně toLowerCase()  

### Čísla

var cislo=1;  
`var soucet=cislo + 10;` ... součet  
var modulo=cislo++ % 3; modulo 2/3=2. cislo se zvětší o 1  
cislo.toString();  

### Pole

`var pole = new Array();` ... prázdné pole  
`var pole = ["hlina", "hnuj", "brazda"];` ... pole řetězců  
pole.[push](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)("pisek") ... přidá další prvek do pole  
`pole.splice(1,1)` ... odstraní hnůj, vrátí hodnotu odstraněných prvků, tedy hnůj  
`pole['barva']="cervena";` ... přidá nečíselný index a nadefinuje hodnotu. Prvek je pole.barva  
`isArray(pole)` ... je pole?  
`pole.length` ... počet prvků  
`var polepoli = [],[](],[);` ... vícerozměrné pole řetězců  
`pole.join(" ");` ... sloučí pole do řetězce, oddělovačem je mezera  

### Objekty

var obj={};  
`obj.name='js'` ... přidání typu  
`var app={version: 1.0, getVersion: function() {return this.version;}}` ... definice objektu s funkcí  
`var app={ add: function(numbers, callback) {var result=0; for (number in numbers) {result=result + numbers[number)}}; if (callback !== undefined) (callback(result);) }` ... definice callbacku  
`app.add([3, 5], function(result) {console.log('Součet je ' + result);})` ... volání callbacku  

### Čas a datum

`var datum = new Date();` ... definice času  
`datum.getTime()` ... v sekundách  
`datum.getFullYear()` ... rok  
`datum.toJSON()` ... převede na JSON  
`Date().getTime()` ... aktuální čas  
`var x=1, interval = setInterval(function() {x++; if (x === 5) {clearInterval()}}, 1000)` ... vytvoří časovou smyčku 4 sekund  
`var interval = setInterval(function() {console.log('ahoj')}, 5000);` ... za 5 vteřin po načtení stránky vypíše ahoj  

`if (typeof x === undefined || x < 0 ) {}` ... undefined - typ nedefinované proměnné  
`isNoN(var)` ... je to Not-a-Number?  
`=` ... je rovno i stejný typ, je rovno, může být jiný typ  

## Konstrukce iterací, smyček, podmínek a funkcí

`if(true) {} else if {} else {}` ... podmínka if  
`switch(age){ case "1": alert("1"); break; case "2": alert("2"); break; default:: alert("default"); break;}` ... klasický case, jako if, else if, else, ale jen na operátor =  
function jmenoFunkce(parametry) { return 0; }  
for(i=1, i<5, i++) {}  
for(variable in array) {document.write(variable)}  
`white(true) {if(true) {break}}` ... break přeruší smyčku  
`do { continue; alert("ahoj")} white(i--<1)` ... continue přeskočí zbytek cyklu, neprovede další příkazy  

## Console

F12 ve Firefoxu nám umožní otevřít konzoli.

## Webové funkce JavaScriptu

console.log();
`alert("Ahoj")` ... vyskakovací okno s textem a jedinou volbou OK  
`var c = confirm('Opravdu opustit stránku?')` ... vyskakovací okno s volbami OK a Cancel, výstup true/false  
`if(c) { alert('zmáčkl jsi OK') }` ... výstup z confirm  
`prompt("Kolik je Ti let", "nevím")` ... vyskočí okno s textovým polem. Druhý nepovinný parametr je výchozí hodnota. Vrátí zadánou hodnotu, nebo false  
`window.localtion = "http://tomas.lipensky.cz/";` ... změní aktuální URL pro aktuální okno  
`escape('$~^#')` ... převede text do URL kódování  
`unescape(text)` ... odstranění escapování  

## DOM

[https://caniuse.com/queryselectorall](https://caniuse.com/queryselectorall) ... ukazuje, které prohlížeče podporují metodu querySelectorAll  
`document.write("I say \"hello " + name + '"' )` ... výstup textu, slepený s proměnnou name  
document.getElementById('id3').style.backgroundColor=red  

```html
<input type'text' id='mojeId'><script>var id=document.getElementById('mojeId'); id.value='hodnota'</script>  
<div id='mojeId2'></div><script>var id=document.getElementById('mojeId2');id.innerHTML='<b>ahoj</b>'</script>  
`element = document.querySelector('nav ul li a')` ... výběre objekt pomocí dotazu, tedy v <nav><ul><li>  
`elements = document.querySelectorAll('nav ul li a')` ... pole – výběre objekty pomocí dotazu, tedy v <nav><ul><li>  
  ```

`element.text` ... textová hodnota elementu  
`element.innertext = 'ahoj'` ... změní hodnotu textu  
`element.innerHTML = '<strong>ahoj</strong>'` ... změní hodnotu HTML  
`element.remove()` ... smaže element  
`element.getAttribute("href")` ... vrátí hodnotu atributu  
`element.hasAttribure("href")` ... vrátí, zda atribut existuje  
element.remove("href")  
`element.offsetLeft` ... velikost okraje zleva  
`element.offsetParent.offsetTop` ... velikost okraje od horního okraje rodičovského objektu  
`element.childNodes` ... vnořené HTML objekty  
`element.style.border = '1px solid #000';` ... nastaví CSS rámeček  
`element.setAttribute('style', 'witdth:100px;height:100px')` ... dynamické měnění stylu  

### Přidání elementu

`newelement = document.createElement('a');`  
`newelement.innerText = 'google';`  
`newelement.setAttribute('href') = 'https://google.com';`  
`document.body.appendChild(element)`  

`window(url, [name], [options], [replace])` ... otevře nové okno s danou URL. name = `_blank`, `_self`, `_parent`, `_top`, `_framename`, options = width, height, ...  
`window("http://tomas.lipensky.cz/", "_blank", "width=100,height=100,scrollbar=no", "true");`  

## Události (events)

onClick, onDblClick, onFocus, onBlur, onMouseDown, onMouseUp, onMouseOver, onMouseMove, onMouseOut, onKeyDown, onKeyUp, onKeyPress  

`<span onDblClick="location.href='index.jsp'">dvakrát klikni</span>` ... změna URL aktuální stránky při kliknutí  
`<a href="#home" onClick="location.reload()'">` ... znovunačtení stránky při kliknutí  
`<a href="#home" onMouseOver="window.open('index.jsp#home')" >` ... otevření nového okna a stránky v něm při kliknutí  
`<a href="javascript: void(0);" ></a>` ... prázdný link, co nic nedělá  

`element.addEventListener('click', function() {console.log('klik')})` ... nastaví naslouchání události, callback volá funkci  
`element.attachEvent('mouseover', function(){})` ... podobně jako addEventListener, ale pro Internet Explorer  

## JSON

`a=["1","a",{"x":"ttmp"}]` ... objekt – pole se smíšenými typy  
`a.toSource()->k` ... převede objekt na JSON objekt (reprezentovaný řetězcem)  
`b=eval("(",j,")")` ... převede JSON objekt na pole  

### Třídění pole

```js
function compare(a,b) {
  if (a.last_nom &lt; b.last_nom)
    return -1;
  if (a.last_nom > b.last_nom)
    return 1;
  return 0;
}

objs.sort(compare);
```

## jQuery

`<script src="jquery.js"></script>` ... inicializace jQuery  
`$(window).ready(function() {alert('Loaded')});` ... selektor – stránka, stav – načteno => vyskočí hláška  
`var MyID = $('#elementID')` ... selektor HTML značky s id='elementID'  
`var tucne = $('.bold')` ... selektor značek s třídou class='bold'  
`var body =  $('body')` ... selektor značky `<body>`  
`var names =  $('[name="name"]')` ... selektor značek, co mají v sobě atribut name="name"  
`$("textarea").focus(function() { $('.bold').css("display", "none") })` ... po kliknutí na `<textarea>` se změní styl CSS na none  
`$("input").hover(function() {$(this).blur()}), function() {$(this).css("border", 0)});` ... při najetí myší na input se daný objekt rozmaže, při odjetí myši se změní styl CSS  

Akce: keypress(), mouseup(), mousedown(), mouseover(), mouseenter(), mouseleave, onmouseout, click, dlbclick, focusin, focusout  
Akce na objektu: append("přidáno")  
`$(this).next().toggle()` ... když display=none, zobrazí prvek, a naopak  
`.hide(), .show()` ... skryje nebo zobrazí prvek; parametr může určovat rychlost v ms  
`fadeIn, fadeOut, fadeToggle, slideUp, slideDown, slideToggle` ... slide – prvek bude překryt dalšími objekty, a tím zmizí  
`.submit()` ... odešle formulář  
`keypress( function(e) { $(this).append(e.keyCode ? e.keyCode : e.which)} )` ... po stisknutí přidá číslo znaku, který byl stisknut. Některé prohlížeče používají which, jiné keyCode  
`$(this).html()` ... vrátí vnitřní HTML značky  
`$("div").html("nic")` ... změní vnitřek značky, v divu se objeví „nic“  
`$(this).animáte({width: "+=100"})` ... zvětší objekt  
`$(this).attr("href")` ... vrátí atribut href  
`$(this).attr("href", "http://tomas.lipensky.cz/")` ... změní atribut href  
`$(this).slideUp(3000, function(alert("kuk")))` ... callback; po dokončení slideUp se provede callback funkce  
`$("#tady").load("file.txt")` ... do elementu #tady načte obsah souboru file.txt  
$.ajax() = jQuery.ajax()  
`$.ajax({url: "file.txt", success: function(data)})` ... po načtení provede funkci, více na [http://api.jquery.com/jQuery.ajax](http://api.jquery.com/jQuery.ajax)
