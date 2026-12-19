---
title: WEB - xml, DTD, XSLT
---

## XML

eXtensible Markup Language

### XML dokument

&lt;?xml veraion="1.0"?&gt; ... specifikace XML verze  

## XSL

[xsl](http://www.w3.org/Style/XSL/) - eXtensible Stylesheet Language - transformace xml

xsltproc [test.xsl](xml/test.xsl) [test.xml](xml/test.xml) ... transformace xml podle vzoru  

### DTD

### XML

cat a.xml | xmllint --xpath "string(//*[name()='ManagedObjectReference'])" - ... vypíše hodnotu uzlu ManagedObjectReference  
cat a.xml | xmllint --xpath "string(//*[name()='ManagedObjectReference'][$i]/@type)" - ... vypíše přepínač "type" z i-tého uzlu ManagedObjectReference  

## XSLT

[XLST tutorial na w3schools](https://www.w3schools.com/xml/xsl_intro.asp)  
[XLST info na whoishostingthis](http://wiht.link/XSLT-intro)

##### Konverzní programy

xsltproc
saxon
4SXLT
Xalan

eXtensible Stylesheet Language Transformations ... část specifikace XSL pro transformace XML do jiných formátů (XML, HTML, txt, csv, pdf, ...)

##### Hlavička

&lt;?xml veraion="1.0"?&gt; ... specifikace XML verze, případný parametr encoding (UTF-8, windows-1250, ...) pro kódování znaků  
&lt;xsl:stylesheet version="1.0" xmlns="http://www.w3.org/1999/XSL/Transform"&gt; ... Specifikace XSLT  
&lt;xsl:stylesheet type="text/css" href="first.css"&gt; ... Specifikace kaskádového stylu  

##### Tělo - obvykle příkazy

&lt;xsl:template match="/PLANETS"&gt; ... vzor pro všechny nalezené bloky PLANETS v kořenu  
&lt;xsl:template match="PLANET"&gt; ... vzor pro všechny nalezené bloky PLANET v aktuálním bloku  

&lt;xsl:value-of select="NAME"/&gt; ... Vloží obsah podbloku NAME  
&lt;xsl:value-of select="."/&gt; ... Vloží obsah aktuálního bloku  
&lt;xsl:value-of select="@COLOR"/&gt; ... Vloží obsah argumentu COLOR u aktuálního bloku (.) - například pro &lt;PLANET COLOR="red" NAME="MARS"&gt;  

&lt;xsl:apply-templates&gt; ... Instrukce pro nalezení vhodného vzoru (template) a jeho implementaci  
&lt;xsl:apply-templates select="DISTANCE"&gt; ... Instrukce pro nalezení vzoru (template) DISTANCE a jeho implementaci  

&lt;xsl:text&gt; ... Vloží daný text (mezery, tabulátory atd.)  
&lt;xsl:text disable-output-escaping="yes"&gt;&amp;!lt;DOCTYPE html PUBLIC "*W3C*DTD XHTML 1.0 Transitional//EN"&amp;gt;  ... Vloží daný text přičemž překládá &amp; znaky  

&lt;xsl:output indent="yes"&gt; ... definice výstupu - výstupní hodnoty budou odsazeny podle bloku  
&lt;xsl:output method="xml"&gt; ... definice výstupu - výstupní hodnoty budou v jazyce (specifikaci) XML - vytvoří hlavičku verze XML  

##### Tělo - speciální výrazy

&lt;xsl:copy&gt; ... zkopíruje (vypíše) aktuální uzel (viz. [copy.xsl](xsl/copy.xsl))  
&lt;xsl:strip-space elements="*"&gt; ... smaže všechny prázdné uzly (viz. [copy.xsl](xsl/copy.xsl)) a smaže přebytečná bílá místa (tabulátory, mezery, nové řádky)  
&lt;xsl:preserve-space elements="MASS DISTANCE"&gt; ... zanechá všechny prázdné uzly a bílá místa (přebije strip-space pro dané uzly) u uzlů MASS a DISTANCE  

## XPath

[XPath na w3schools](http://www.w3schools.com/xsl/xpath_intro.asp) ... procházení a filtrování XML  

## XQuery

[XQuery na w3schools](http://www.w3schools.com/xsl/xquery_intro.asp) ... vyhledávání v XML jako v SQL (for $x in doc("books.xml")/bookstore/book where $x/price&gt;30 order by $x/title return $x/title
