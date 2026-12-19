---
title: term-ansicolor
---

## Perl - Term::ANSIColor

```perl
use Term::ANSIColor;

printf "šedě a %4.4s\n", colored( 'barevně', 'magenta' );
$Term::ANSIColor::AUTORESET = 1; ... po každém barevném tisku reset barvy
print BOLD BLUE "Modrý text.\n"; ... barevný text
```
