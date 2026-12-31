---
title: UNIX - C
---

`so` ... shared objects – sdílené knihovny  
`.a` ... statické knihovny  
`LD_LIBRARY_PATH` ... cesta ke knihovnám  
`LIBPATH` ... cesta ke knihovnám  

`ar -x libssl.a` ... rozbalí knihovny zabalené v archivu `libssl.a`  
`ar -a -v libssl.so libssl.a` ... zabalí knihovnu `libssl.so` do archivu  
`ld -rpath "/usr/local/ssl" -shared -o libssl.so *.o` ... slinkuje knihovny `*.o` do `libssl.so` v adresáři `/usr/local/ssl`  
`ldd cesta/program` ... ukáže, které knihovny používá
