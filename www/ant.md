---
title: Ant
---

Apache ANT - program, který je alternativou pro make pro javovské aplikace. Má za úkol zautomatizovat vytváření programu pomocí nadefinovaných cílů, tedy například kompilace, provádění testů atd.

## Externí odkazy

## Minimální definice

`<?xml version="1.0" encoding="iso-8859-2" standalone="yes"?>` ... definice XML dokumentu  
`<project name="minimální projekt" basedir="." default="pozdrav">` ... celý dokument musí být uzavřen ve značkách `project`  
`<target name="pozdrav">` ... definice cíle. Musí existovat alespoň 1 cíl – výchozí, který je u parametru `default` ve značce `project`  
`<!-- Vypíše pozdrav -->` ... komentář  
`<echo message="Ahoj"/>` ... výpis na obrazovku  
`</target>` ... ukončení cíle  
`</project>` ... ukončení projektu  

## Základní příkazy ANTu

`<project name="a" depends="b,c">` ... definice cíle, název je povinný, závislosti jsou nepovinné. Závislosti provedou akce b a c před akcí a  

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

`<property name="applicationName" value="APP1"/>`
