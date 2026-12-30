---
title: Soubory
---

## CSV

`q -t -H "SELECT hashed_source_machine,count(*) FROM ./clicks.csv GROUP BY hashed_source_machine"` ... práce s CSV pomocí SQL příkazů  
[`textql`](https://github.com/dinedal/textql) ... další program na SQL dotazování na CSV  
`join -t ',' soubor1 soubor2 -a1` ... spojení CSV souborů (pravý join)  
[`csv2html.sh`](http://giantdorks.org/alain/bash-and-awk-to-convert-delimited-data-csv-tsv-etc-to-html-tables/) `test.csv`  

## JSON

[`jq`](../os/jq.md) ... zobrazení JSON v čitelné formě, selekty a transformace  
[`csv2json.sh`](https://gist.github.com/dsliberty/3de707bc656cf757a0cb) ... konvertor CSV na JSON
