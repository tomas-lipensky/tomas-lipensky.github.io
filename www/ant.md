---
title: Ant
---

Apache ANT - program, který je alternativou pro make pro javovské aplikace. Má za úkol zautomatizovat vytváření programu pomocí nadefinovaných cílů, tedy například kompilace, provádění testů atd.

## Externí odkazy

## Minimální definice

&lt;?xml version="1.0" encoding="iso-8859-2" standalone="yes"&gt; ... definice xml dokumentu  
&lt;project name="minimální projekt" basedir="." default="pozdrav"&gt; ... celý dokument musí být uzavřen ve značkách projekt  
&lt;target name="pozdrav"&gt; ... definice cíle. Musí existovat alespoň 1 cíl - výchozí, který je u parametru default ve značce project  
&lt;!-- Vypíše pozdrav --&gt; ... komentář  
&lt;echo message="Ahoj"\&gt; ... Výpis na obrazovku  
&lt;/target&gt; ... ukončení cíle  
&lt;/project&gt; ... ukončení projektu  

## Základní příkazy ANTu

&lt;project name="a" depends="b,c"&gt; ... definice cíle, název je povinný, závislosti jsou nepovinné. Závislosti provedou akce b a c před akcí a  

### Příklad projektu na WebSphere

```xml
<project name="Jméno projektu" default="init">
  <property file="ant.properties"/>
  <target name="init">
    <tstamp/>
    <echo message="--- build of ${ant.project.name} started at ${TSTAMP} on ${TODAY} by ant v.${ant.version} ---"/>
  </target>

  <target name="stopApplication" description="Stop the specified application">
    <echo message="--- Stopping the ${applicationName}"/>
    <wsadmin script="${softwareDir}\stopApplication.py" lang="jython" profile="{$softwareDir}\profile.py" port="${portNB}" conntype="soap">
      <arg value="${applicationName}">
      <arg value="${clusterName}">
    </wsadmin>
  </target>

  <taskdef name="wsadmin" classname="com.ibm.websphere.ant.tasks.WsAdmin"/>
</project>
```

&lt;property name="applicationName" value="APP1"&gt;
