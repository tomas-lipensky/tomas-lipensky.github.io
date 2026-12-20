---
title: lin-konfigurace
---

## Ubuntu

[Ubuntu](Ubuntu) - apt remove example-content #… odebere zbytečný balíček - písničku a video

LVM šifrované na úrovni PV nebo [LV](https://petrnosek.cz/lvm-a-sifrovani-dat-na-hdd-pomoci-dm-crypt-luks/)? LV, protože si můžeme vybrat, jaké LV nešifrovat a které šifrovat. Lépe se přenášejí mezi PV, bezpečnější, chráněné proti přenosu na nechráněné PV  

root LV - šifrovat či nešifrovat? Šifrovat = chrání proti nabootování z dočasného media a podstrčení uživatele se sudo právy, který při běhu rozšifrovaného disku přistoupí na počítač i proti jiným změnám konfigurace  

## Pravidelné čištění Snap balíčků

`snap list | grep disabled`  
`snap remove &&--revision=45 název_balíčku`  

## update balíčků

Update může způsobit nefunkčnost, lépe provádět update kontrolovanou cestou (1x týdně/14 dní/měsíc/při problémech)  

## bezpečnost

## Historie, audit
