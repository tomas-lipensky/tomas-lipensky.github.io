---
title: Java aplikace
---

## Interní a Externí odkazy

[Aplikační servery](../www/index.html)  
[Programovací jazyk java](../dev/java.html)  
[J2EE](../www/j2ee.html)  
[Testcontainers](https://testcontainers.com/guides/getting-started-with-testcontainers-for-java/) ... definování Docker test kontejnerů v Maven projektu, kontejner se vytvoří pouze na test v režii Maven buildu  

## Nástroje z příkazové řádky a JVM přepínače

`java balik.program` ... spustí balík/program.class  
`java -jar a.jar` ... spustí a.jar  
`jar` ... balení, rozbalování jávovských souborů (tříd) do jednoho balíčku (používá zip)  
`jar tf util.jar` ... vylistuje třídy z balíčku  
`javap -classpath util.jar com.myproject.add` ... vylistuje metody pro třídu com/myproject/add.class z balíku util.jar  
`kill -3 PID` ... provede thread dump procesu – nezabije  

### JVM přepínače

`java -version` ... verze javy  
`java -XshowSettings:vm -version` ... ukáže max. velikost heapy, další možnosti: all, locale, properties  
1.XX:+PrintFlagsFinal ... ukáže parametry javy  
2.XX:MinRAMPercentage=50.0 -XX:MaxRAMPercentage=80.0 ... procentuální nastavení velikosti heapy, užitečné na kontejnerech  
3.Xdump:directory=/logs ... nastavení cesty pro dumpy  
4.Xdump:java:defaults:file=javacore_last.txt ... název souboru pro thread dump  
5.Xdump:heap:defaults:file=heapdump_last.phd ... název souboru pro heap dump  
6.Xdump:system:none ... vypne systémový dump  
7.Xdump:snap:none ... vypne snap dump  
8.Xdump:jit:none ... vypne jit dump  
9.Xdump:java:events=systhrow,filter=java/lang/OutOfMemoryError ... thread dump když je OutOfMemoryError  
10.Xdump:heap:events=systhrow,filter=java/lang/OutOfMemoryError ... heap dump, když je OutOfMemory  
11.Xss256k ... velikost stacku  

### Balíček java-VERZE-openjdk-devel

`javac balik/program.java` ... zkompiluje zdrojový kód v adresáři balik na balik/program.class  
`javadoc` ... vytváří html přehled tříd a funkcí pomocí komentářů /** */  
`javap program` ... zkompiluje program.java do program.p mezikódu javy  
`jcmd 7 help` ... seznam možných operací  
`jcmd 7 Dump.java` ... vytvoří javacore.txt  
`jcmd 7 GC.run` ... provede garbage collection  
`jdmpview -core /application/heapdump.20240213.122917.7.0003.phd` ... prohlížení dumpu  
`jdb` ... java debugger  
`jmap -histo 7` ... ukáže která třída má kolik paměti  
`jps` ... vypíše všechny java procesy – PID + zkrácené jméno třídy  
`jps -l` ... vypíše všechny java procesy – PID + plné jméno třídy  
`jps -m` ... vypíše všechny java procesy – PID + zkrácené jméno třídy + parametry, které jdou do třídy main  
`jps -v` ... vypíše všechny java procesy – PID + zkrácené jméno třídy + všechny parametry  
`jstat [-class](http://download.oracle.com/javase/1,5.0/docs/tooldocs/share/jstat.html) PID 5000 5` ... Statistiky o chování classloaderu procesu PID po 5 sekundách, 5 opakování  
`jstat -compiler` ... Statistics of the behavior of the HotSpot Just-in-Time compiler.  
`jstat -gc` ... Statistics of the behavior of the garbage collected heap.  
`jstat -gccapacity` ... Statistics of the capacities of the generations and their corresponding spaces.  
`jstat -gccause` ... Summary of garbage collection statistics (same as -gcutil), with the cause of the last and current (if applicable) garbage collection events.  
`jstat -gcnew` ... Statistics of the behavior of the new generation.  
`jstat -gcnewcapacity` ... Statistics of the sizes of the new generations and its corresponding spaces.  
`jstat -gcold` ... Statistics of the behavior of the old and permanent generations.  
`jstat -gcoldcapacity` ... Statistics of the sizes of the old generation.  
`jstat -gcpermcapacity` ... Statistics of the sizes of the permanent generation.  
`jstat -gcutil` ... Summary of garbage collection statistics.  
`jstat -printcompilation` ... HotSpot compilation method statistics.  
`jinfo PID` ... informace o java procesu a o javě  
`jmap PID` ... Přiřazení paměti v procesu  
`ps -T -p 7` ... seznam vláken procesu, včetně třídy  

### Ostatní nástroje

[IBM Monitoring and Diagnostic Tools for Java – Health Center](http://www.ibm.com/developerworks/java/jdk/tools/healthcenter/) – monitorovací a vyšetřovací nástroj na IBM Java procesy  
[ANT](../dev/ant.html) ... nástroj na sestavování aplikací (kompilace, balíčkování atd.)  
JCoverage ... Nástroj na vyhodnocení pokrytí kódu testovacími procedurami JUnit  
JSwat ... grafický jdb  
JUnit ... testování procedur  
Pmd ... statické testování zdrojového kódu  
JMeter ... testování výkonnosti http, ftp, ldap, soap atd. aplikací  
[Maven](../dev/maven.html) ... správa projektu  

### Scénáře

### Analýza CPU náročnosti

`top -H -p 6` ... interaktivní sledování vláken a jejich CPU zdrojů  
`ps -eT -o pid,tid,pcpu,comm` ... seznam vláken, názvů tříd a jejich CPU využití  
`kill -3 6` ... pošle signál do JVM, ať se vygenerují dumpy  
`printf "0x%x\n" 65` ... převede Thread ID 20 na hexadecimální tvar vyskytující se v javacore, např. na 0x65  
`grep 0x41 -A3 -B3 javacore.20260316.122151.7.0001.txt` ... nalezne thread 65 v Javacore dumpu  
`grep THREADINFO javacore.XXX.txt` ... seznam tříd
