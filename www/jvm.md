---
title: JVM a přepínače
---

1.Dhttp.proxyHost=webcache.mydomain.com ... nastavení http proxy serveru  
2.Dhttp.proxyPort=8080 ... nastavení http proxy portu  
3.DsocksProxyHost=socks.mydomain.com ... nastavení socks proxy serveru jako výchozí komunikační prostředek  
4.DsocksProxyPort=1080 ... nastavení socks proxy portu  

java [-Xdump:help](http://www-01.ibm.com/support/docview.wss?uid=swg21242497) ... help k přepínači -Xdump  

1.[Xdump](https://www.ibm.com/support/knowledgecenter/en/SSYKE2_8.0.0/com.ibm.java.lnx.80.doc/diag/tools/dump_agents.html):java+heap+system+snap:events=user ... nastaví JVM, že při signálu se vytvoří Java core dump, system core dump, heap dump a snap dump  
kill -3 PID ... s předchozí konfigurací se dá signál JVM a vytvoří se dumpy  
dump /f soubor ... Na Windows po stažení WinDbg lze udělat to samé  
$JAVA_HOME/jre/bin/jextract systemcoredumpsoubor ... zpracuje vytvořený dump. Ten se dá pak poslat na SW support
