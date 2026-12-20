---
title: Soubory
---

## csv

q -t -H "SELECT hashed_source_machine,count(*) FROM ./clicks.csv GROUP BY hashed_source_machine" ... Prace s CSV pomoci SQL prikazu  
[textql](https://github.com/dinedal/textql) ... dalsi program na SQL dotazovani na CSV  
join -t ','  soubor1 soubor2 -a1 ... spojeni CSV souboru (pravy join)  
[csv2html.sh](http://giantdorks.org/alain/bash-and-awk-to-convert-delimited-data-csv-tsv-etc-to-html-tables/) test.csv  
      
## json

[jq](../os/jq.md) - zobrazeni JSON v citelne forme, selekty a transofromace  
[csv2json.sh](https://gist.github.com/dsliberty/3de707bc656cf757a0cb) ... konvertor csv na json
