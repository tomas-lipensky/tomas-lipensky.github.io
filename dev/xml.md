---
title: WEB - xml, DTD, XSLT
---

## XML

eXtensible Markup Language

### XML dokument

`<?xml version="1.0"?>` ... specifikace XML verze  

## XSL

[xsl](http://www.w3.org/Style/XSL/) - eXtensible Stylesheet Language - transformace xml

`xsltproc test.xsl test.xml` ... transformace xml podle vzoru, soubory [test.xsl](xml/test.xsl) a [test.xml](xml/test.xml)  

### DTD

### XML

`cat a.xml | xmllint --xpath "string(//*[name()='ManagedObjectReference'])" -` ... vypíše hodnotu uzlu ManagedObjectReference  
`cat a.xml | xmllint --xpath "string(//*[name()='ManagedObjectReference'][$i]/@type)" -` ... vypíše přepínač "type" z i-tého uzlu ManagedObjectReference  

## XSLT

[XSLT tutorial na w3schools](https://www.w3schools.com/xml/xsl_intro.asp)  
[XSLT info na whoishostingthis](http://wiht.link/XSLT-intro)

### Konverzní programy

- xsltproc  
- saxon  
- 4XSLT  
- Xalan  

eXtensible Stylesheet Language Transformations ... část specifikace XSL pro transformace XML do jiných formátů (XML, HTML, txt, csv, pdf, ...)

### Hlavička

`<?xml version="1.0"?>` ... specifikace XML verze, případný parametr encoding (UTF-8, windows-1250, ...) pro kódování znaků  
`<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform">` ... specifikace XSLT  
`<?xml-stylesheet type="text/css" href="first.css"?>` ... specifikace kaskádového stylu  

### Tělo - obvykle příkazy

`<xsl:template match="/PLANETS">` ... vzor pro všechny nalezené bloky PLANETS v kořenu  
`<xsl:template match="PLANET">` ... vzor pro všechny nalezené bloky PLANET v aktuálním bloku  

`<xsl:value-of select="NAME"/>` ... vloží obsah podbloku NAME  
`<xsl:value-of select="."/>` ... vloží obsah aktuálního bloku  
`<xsl:value-of select="@COLOR"/>` ... vloží obsah argumentu COLOR u aktuálního bloku (.) - například pro `<PLANET COLOR="red" NAME="MARS">`  

`<xsl:apply-templates>` ... instrukce pro nalezení vhodného vzoru (template) a jeho implementaci  
`<xsl:apply-templates select="DISTANCE">` ... instrukce pro nalezení vzoru (template) DISTANCE a jeho implementaci  

`<xsl:text>` ... vloží daný text (mezery, tabulátory atd.)  
`<xsl:text disable-output-escaping="yes">&lt;!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"&gt;</xsl:text>` ... vloží daný text, přičemž entity převede na znaky  

`<xsl:output indent="yes">` ... definice výstupu - výstupní hodnoty budou odsazeny podle bloku  
`<xsl:output method="xml">` ... definice výstupu - výstupní hodnoty budou v jazyce (specifikaci) XML - vytvoří hlavičku verze XML  

### Tělo - speciální výrazy

`<xsl:copy>` ... zkopíruje (vypíše) aktuální uzel (viz [copy.xsl](xsl/copy.xsl))  
`<xsl:strip-space elements="*">` ... smaže všechny prázdné uzly (viz [copy.xsl](xsl/copy.xsl)) a smaže přebytečná bílá místa (tabulátory, mezery, nové řádky)  
`<xsl:preserve-space elements="MASS DISTANCE">` ... zanechá všechny prázdné uzly a bílá místa (přebije strip-space pro dané uzly) u uzlů MASS a DISTANCE  

## XPath

[XPath na w3schools](http://www.w3schools.com/xsl/xpath_intro.asp) ... procházení a filtrování XML  

## XQuery

[XQuery na w3schools](http://www.w3schools.com/xsl/xquery_intro.asp) ... vyhledávání v XML jako v SQL (`for $x in doc("books.xml")/bookstore/book where $x/price>30 order by $x/title return $x/title`)
