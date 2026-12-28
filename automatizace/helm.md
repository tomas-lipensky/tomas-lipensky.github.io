---
title: Helm
---

{% raw %}

## Bloky/akce

### Komentáře

```yaml
{{ /* komentář */ }}
```

### Define/include

Definice funkce

```yaml
{{- define "TL.vypisObraz" -}}
velikost: .Values.obraz.velikost
{{- end -}}
obraz: {{ include "TL.vypisObraz" $ }}
```

```yaml
{{ if eq .Values.hodnota "ahoj"}}
  # Něco
{{ else if eq .Values.hodnota "cau" }}
  # Něco
{{ else }}
  # Jinak
{{ end }}
```

### With

Změní rozsah operátoru ., tedy blok.

```yaml
{{ with .Values.doma }}
  vKuchyni: {{.vkuchyni}}
{{end}}
```

V bloku je `.vkuchyni` dostupné jako `.Values.doma.vkuchyni`.

### Range

Blok for-each

```yaml
barvy: |-
    {{- range .Values.barvy }}
    - {{ . | title | quote }}
    {{- end }}
```

## Operátory

`velikost: ![ required "Je potřeba zadat velikost" .Values]( required "Je potřeba zadat velikost" .Values.velikost )` ... validace, zda je proměnná definovaná

```yaml
{{- if not (has .Values.lidi "Tom") }}
{{- fail "proměnná lidi musí obsahovat Toma" }}
{{- end }}
```

 ... ukončení běhu se zprávou, určené např. k validaci proměnných  

### Proměnné

`$promenna := "aaa"` ... nastavení proměnné  
`.Value.aaa.bbb` ... odkaz na proměnnou z values aaa.bbb  
`index "aaa" "bbb.ccc"` ... odkaz na proměnnou, pokud obsahuje „divné“ znaky, jako jsou tečky, pomlčky atd.  

### Seznamy - list

`splitList "/" $.Values.image.name` ... rozseká řetězec na seznam, oddělovač "/"  
`last` ... vrátí poslední prvek pole/seznamu  
`first` ... vrátí první prvek pole/seznamu  
`list $ .`  

### Logické operátory

`contains "rn" "Brno"` ... true, když řetězec obsahuje podřetězec rn  
`hasPrefix "Brn" .Value.mesto` ... true, když řetězec obsahuje prefix Brn  
`hasSuffix "no" "Brno"` ... true, když řetězec obsahuje koncovku no  
`and () ()` ... logický a operátor  
`or () ()` ... logické nebo  
`not ()` ... negace  

### Řetězce

`cat "ahoj" "muj" "kamaráde"` ... spojí texty do jednoho řetězce, tedy „ahoj můj kamaráde“  
`indent 2` ... udělá odsazení textu dvěma mezerami  
nindent 4 ... udělá nový řádek a odsazení 4 mezery  
`randAlphaNum` používá znaky 0-9, a-z a A-Z  
`randAlpha` používá znaky a-z a A-Z  
`randNumeric` používá znaky 0-9  
`randAscii` používá všechny tisknutelné znaky ASCII  
`replace " " "-"` ... nahradí řetězec řetězcem, např. „jsi nej kamarád“ přepíše na „jsi-nej-kamarad“  
`quote` ... vloží text do dvojitých uvozovek  
`squote` ... vloží text do jednoduchých uvozovek

{% endraw %}
