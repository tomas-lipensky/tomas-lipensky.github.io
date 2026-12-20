---
title: WebSphere Application Server
---

## Interní odkazy

[WAS](was.html)

## Generování snapů, dumpu atd.

## Prohlížení logů, snapů, dumpu atd.

Řídí je parametr -Xdump - tzv. dump agent.

#### Snap traces - Snap.*.trc

Obsahují stopovací body (tracepoint data), která se drží v stopovacích bugrech. Lokace v profilu, např. /usr/WebSphere/v7/Profiles/node01

<dl>
java com.ibm.jvm.format.TraceFormat  Snap.20131027.144227.12648526.0004.trc -summary ... prohlížení Snap.*.trc souboru
java com.ibm.jvm.format.TraceFormat  Snap.20131027.144227.12648526.0004.trc -uservmid 30e41e00 ... podrobné informace o VMID
</dl>

#### Javadumps - javacore.*.txt

Javadumpy jsou analýzy JVM, obsahující informace o vláknech, načtených třídách a heap statistikách. Java parametr -Xdump:java ovlivňuje, co se bude dít při signálech jako např. SIGQUIT nebo vážných situacích

<dl>
	kill -3 PID ... vytvoří thread dump
	wsadmin příkaz k vyvolání AdminControl.invoke(objName,'dumpThreads')
    IBM Support Assistant - IBM Thread and Monitor Dump Analyzer
</dl>

#### system dumps - core.*.dmp

Java parametr -Xdump:system:events=vmstop,file=my.dmp ovlivňuje vytváření heap dumpu.

<dl>
	jextract -Xrealtime <core_file>
	jdmpview -Xrealtime -zip <zip file>
	jextract -Xrealtime -nozip <core_file>
	jdmpview -Xrealtime -core <core file>
IBM Support Assistant - IBM Thread and Monitor Dump Analyzer
IBM Support Assistant - IBM Monitoring and Diagnostic Tools for Java - Dump Analyzer
</dl>

#### heap dumps

Obvykle soubory phd. Java parametr -Xdump:none -Xdump:heap:events=vmstop,opts=PHD+CLASSIC

<dl>
	Memory Dump Diagnostic for Java™ (MDD4J) ... na prohlížení Heap dumpu
	Proměnné WASu:
	IBM_HEAPDUMPDIR ... lokace heap dumpu
    IBM_HEAPDUMP_OUTOFMEMORY ... true - zapne generování heap dumpu při OutOfMemory problému
    IBM_HEAPDUMPIBM_HEAP_DUMP ... true - aktivuje produkci heapdumpů při volání signálu
    JAVA_DUMP_OPTS ... [podmínky](http://publib.boulder.ibm.com/infocenter/realtime/v1r0/topic/com.ibm.rt.doc.10/diag/tools/dumpagents_env.html) za jakých se tvoří dumpy
</dl>

#### Console dumps

Výstup jde do stdout a stderr. Aktivuje se java parametrem -Xdump:console:events=thrstart+thrstop,range=1..1

#### ffdc
