---
title: JQ
---

## Externí odkazy

[JQ manual](https://stedolan.github.io/jq/manual/#tostring)  

## jq přepínače

1.r ... zobrazí jen hodnotu, nevkládá ji do uvozovek  

## jq příkazy

`select(.pole == "hodnota")` ... selekce, výběr, filtr = zobrazí jen hodnoty splňující podmínku  
`map(.hodnota) = .[] | .hodnota` ... vloží hodnoty do seznamu  
`tonumber`  
`tostring`  
`[:4]`

## Příklady

`cat soubor.json | [jq](https://stedolan.github.io/jq/manual/) -r '.automatic.filesystem | map([.mount, .kb_used, .kb_size] )' | jq -r '.[] | @csv'` ... převede JSON do CSV  
`cat soubor.json | jq -r '.rows | map([.name, .chef_environment, .automatic.os, ('`date +%s`' - .automatic.ohai_time | tostring)] | join(", ")) | join("\n")'` ... další způsob převodu do CSV  
`echo '[{"a": "b"}, {"a": "c"}]' | jq '.[] | .a'` ... vypíše „b“ a „c“  
`echo '[{"a": "b"}, {"a": "c"}]' | jq '.[] | {text: .a}'` ... vypíše {"text": "b"}, {"text": "c"}  
`echo '[{"a": "b"}, {"a": "c"}]' | jq '[.[] | {text: .a}]'` ... vypíše [{"text": "b"}, {"text": "c"}]  
`cat az_vm_list-d_live.json | jq -r '.[] | select(.storageProfile.osDisk.osType == "Windows") | "\(.name)\t'` ... výběr pouze určitých záznamů, formátování výstupu  

## Spojování JSON souborů

`jq -s add soubor1.json soubor2.json` ... spojí/sloučí 2 a více JSON souborů. Respektuje strukturu objektu  
`jq -s .` ... spojí vstupní objekty do pole (1. objekt pole = 1. objekt/soubor, 2. objekt pole = 2. objekt/soubor, ...)  
`jq '.[]' soubor1.json soubor2.json` ... spojí JSON objekty. [{soubor1.objekt1}], [{soubor1.objekt2}], ... [{soubor2.objekt1}], ...  
`jq -s .  soubor1.json soubor2.json` ... spojí JSON objekty. [{soubor1.objekt1}, {soubor1.objekt2}, ...], [{soubor2.objekt1}, ...]({soubor1.objekt1}, {soubor1.objekt2}, ...], [{soubor2.objekt1}, ...)  
`jq --slurp "[.[] | .[]" 1.json 2.json` ... spojí JSON objekty. [{soubor1.objekt1}, {soubor1.objekt2}, ... {soubor2.objekt1}, ...]  

## Převod typu

`echo '[{"number": 1, "string": "one"}]' | jq '.[] | .string + ": " + (.number|tostring)'` ... převede objekt .number na text  
`echo '[{"number": 1, "string": "one"}]' | jq -r '.[] | [ .string, .number|tostring ] | join(": ")'` ... další možnost téhož  

## Převod TXT na JSON

`jq '. | split("\n") | map( {value: .} ) | {rules: .} ' -R -s rules.txt` ... vytvoří JSON strukturu, kde .rules je pole objektů s klíčem "value" a hodnotou daného řádku TXT souboru  
`jq '. | split("\n") | map( split("\t") | {value: .[0], tag: .[1]} ) | {rules: .} ' -R -s rules.txt` ... z TXT každý řádek rozdělí podle tabulátoru a zapíše ho do JSON (1. hodnota jde do .rules.value, druhá do .rules.key  
