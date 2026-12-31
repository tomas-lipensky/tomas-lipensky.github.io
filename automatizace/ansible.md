---
title: ansible
---

{% raw %}

## Odkazy

[galaxy.ansible.com](https://galaxy.ansible.com/) ... veřejná knihovna rolí  

## Klient

`ansible win -i hosts win_ping`  
`ansible win -i hosts win_reboot`  
`ansible win -i hosts wait_for_connection`  
`ansible localhost -m ping` ... otestuje spojení pro Ansible  
`ansible localhost -m command -a uptime` ... spustí příkaz `uptime`  
`win_regedit`  
`win_regmerge`  

`ansible-playbook playbook.yaml --syntax-check`  
`ansible-playbook --connection=local --inventory 127.0.0.1, playbook.yml -e ansible_python_interpreter=/usr/bin/python3` ... spustí playbook lokálně na místním počítači, nastaví Python 3 místo Pythonu, pokud jsou nainstalované oba  
`ansible-playbook -i inventory/hosts --limit testserver playbook1.yml` ... spuštění playbooku na omezeném seznamu z inventáře  
`ansible-playbook playbooktags.yml --tags untagged,tag1` ... provede jen neotagované tasky a tasky s tagem `tag1`  
`ansible-playbook playbooktags.yml --skip-tags=install,mydir` ... vynechá otagované tasky s tagy `install` a `mydir`  
`ansible-playbook playbooktags.yml --extra-vars action=install` ... nadefinuje nebo přepíše proměnnou či fakt  

## Playbooky

### Obecná konstrukce běhu – play

`name:`  
`hosts:` ... seznam nodů nebo skupin, na které se budou tasky aplikovat  
`serial: 1` ... úroveň paralelizace  
`ignore_unreachable: true` ... přeskočení nedostupných nodů  
`vars:` ... proměnné  
`tasks:` ... seznam tasků  
`handlers:` ... handlery – akce, které se podmíněně spustí při konkrétních změnách v tasku  

### Task

#### Nepovinné, doplňující parametry

`name:` ... jméno tasku  
`tag:` ... jméno tagu – tagy označují, co se provede a co ne  
`when:` ... podmínka, za které se task provede  
`register: command_result` ... proměnná, do které se uloží výstup tasku  
`delegate_to:` ... určí se node, na kterém se task provede, například `localhost`  
`vars:` ... proměnné pro task  
`ignore_errors: true` ... task se považuje za úspěšný, i když nastanou chyby  
`ignore_unreachable: false` ... úspěch, i když je node nedostupný  
`failed_when: "'FAILED' in command_result.stderr"` ... informace, kdy se považuje task za neúspěšný  
`changed_when: "bass_result.rc != 2"` ... definuje, kdy se task považuje za změnu konfigurace  

#### Typy tasků

`debug:` ... výpis proměnných  
`set_fact:` ... nastavení proměnných  
`shell:` ... provedení akce v shellu  
`fail:` ... ukončení běhu  
`import_tasks:` ... načte tasky z jiného souboru  
`include_role:` ... vloží roli (playbooky definované v extra adresáři, něco jako modul, nebo knihovna)  
`uri:` ... HTTP/HTTPS volání  
`block:` ... blok tasků, více v sekci block  
`tempfile:` ... vytvoří dočasný soubor, který se po skončení automaticky smaže  
`read_csv:` ... načte soubor CSV  

#### Blok

`block:` ... vytvoří blok tasků  
`always:` ... provede se vždy, i když se blok přeruší z důvodu chyby, například při čištění  
`rescue:` ... provede se, pokud dojde k chybě  

`handler:` ... volání tasku pouze tehdy, když dojde ke změně  

### Výrazy

`promenna.json.tag_list | lower` ... (string) výraz, ve kterém se objekt `tag_list` proměnné typu JSON převede na malá písmena  
`selectattr('vg_name', 'equalto', 'vgapplis')` ... (list) výběr podle atributu  
`json_query(sum_query)` ... (list) – výraz v JSONu  
`list` ... (list) – převede na jednoduchý seznam  
`sum` ... (číslo) – sečte  
`first` ... (prvek) – první položka seznamu  
`length > 0` ... (číslo) velikost seznamu je větší než 0  
`is defined` ... (boolean) – je definována  
`select('match', '^(eth|wlan)[0-9]+') | list` ... výběr ze seznamu  
`in LIST` ... (boolean) – je prvek obsažen v seznamu?  

## Filtry Jinja2

`{{ secrets | to_nice_yaml( width=150, explicit_start=True, explicit_end=True) }}` ... naformátuje datový objekt do YAML

{% endraw %}
