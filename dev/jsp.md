---
title: Java Servlet Pages
---

## Odkazy:

[JAVA API Docs](http://docs.oracle.com/javaee/6/api/index.html) on Oracle  
[JAVA](java.html)  

## HTML - Skriptovací značky

Jsou jednotlivé příkazy, je k dispozici [8 objektů](http://www.tutorialspoint.com/jsp/jsp_implicit_objects.htm)

&lt;%= [request](http://www.roseindia.net/jsp/requestobjectinjsp.shtml).getParameter ("title") %&gt; ... vypíše GET parametr "title"  
&lt;%= request.getRemoteHost () %&gt; ... vypíše počítač klienta  
&lt;%= [response](http://www.exforsys.com/tutorials/jsp/jsp-response-object.html).setContentType ("text/plain") %&gt; ... odpověď bude prostý text  
&lt;%= [session](http://www.exforsys.com/tutorials/jsp/jsp-implicit-and-session-objects.html).getId ("title") %&gt; ... vypíše id sezení  
&lt;%= new java.utilDate() %&gt; ... vypíše čas  
&lt;%= out.println ("ahoj") %&gt; ... vypíše ahoj  
&lt;%= [config](http://docs.oracle.com/javaee/6/api/javax/servlet/ServletConfig.html).getInitParameter("hello");%&gt; ... získá parametr hello z web.xml 

### JSP XML Skriptovací značky

V xml dokumentech se nepoužívá &lt;% a %&gt; ale &lt;[jsp:expression](http://www.roseindia.net/jsp/xml-xhtml-jsp.shtml)&gt; a &lt;jsp:/expression&gt;]]

&lt;jsp:expression&gt; request]].getParameter ("title") &lt;jsp:/expression&gt;

### JSP HTML Skriptlety

Jsou části kódu, které se vkládají do zkompilovaného servletu z JSP

&lt;% String queryData = request.getQueryString();  
&lt;% if (pravda) { %&gt; ahoj &lt;% } %&gt; ... vypíše ahoj, pokud proměnná pravda je pravdivá  
out.println ("Attached GET data: " + queryData); %&gt; ... Skriptlet, který vypíše připojené GET data  
&lt;jsp:scriptlet&gt; if (Math.random() < 0.5) { &lt;/jsp:scriptlet&gt; MENSI &lt;jsp:scriptlet&gt; } &lt;/jsp:scriptlet&gt; ... skriptlet, který podmíněně vypíše MENSI  

### JSP XML Skriptlety

Vkládají se do dvojic &lt;jsp:scriptlet&gt; a &lt;/jsp:scriptlet&gt;

&lt;% String queryData = request.getQueryString();  
out.println ("Attached GET data: " + queryData); %&gt; ... Skriptlet, který vypíše připojené GET data  
&lt;jsp:scriptlet&gt; if (Math.random() < 0.5) { &lt;/jsp:scriptlet&gt; MENSI &lt;jsp:scriptlet&gt; } &lt;/jsp:scriptlet&gt; ... skriptlet, který podmíněně vypíše MENSI  

### JSP HTML Deklarace

Jsou části kódu, které se dávají do hlavního těla třídy servletu (mimo jspService, něco jako do init u skriptletu)

&lt;%! private int accessCount = 0; !&gt; ... vytvoří proměnnou  

### JSP XML Deklarace

Vkladaji se mezi &lt;jsp:declaration&gt; a &lt;jsp:declaration&gt;

### JSP HTML Direktivy

&lt;%@ page import="package.class,java.util.*" %&gt; ... naimportování třídy, která pak bude k dispozici  
&lt;%@ page contentType="text/plain" %&gt; ... Volba typu Content-Type (to samé jako response.setContentType třída)  
&lt;%@ page contentType="application/vnd.ms-excel" %&gt; ... Volba typu Content-Type (to samé jako response.setContentType třída)  
&lt;%@ page isThreadSafe="true" %&gt; ... JSP pojede v single thread módu  
&lt;%@ page session="false" %&gt; ... znemožní použití session (sezení)  
&lt;%@ page buffer="32kb" %&gt; ... nastaví velikost vyrovnávací paměti na 32kb - požadavek se odešle uživateli, až bude mít 32 kb  
&lt;%@ page autoflush="true" %&gt; ... vyrovnávací paměť (buffer) se automaticky vyprázdní, dojde-li k přetečení (jinak výjimka)  
&lt;%@ page info="Info o tomto JSP" %&gt; ... Text, který se vyvolá třídou getServletInfo  
&lt;%@ page import="package.class,java.util.*" %&gt; ... naimportování třídy, která pak bude k dispozici  
&lt;%@ page errorPage="chyba_zpracovani.html" %&gt; ... v případě neošetřené výjimky se zobrazí nadefinovaná stránka  
&lt;%@ page isErrorPage="true" %&gt; ... tato stránka se chová jako chybová (je stránkou, na kterou odkazuje errorPage, výjimka se zobrazí pomocí JSP značky "exception", nebo třídou skriptletem exception.printStackTrace (new PrintWriter(out));  
&lt;%@ include file="navigacni_pruh.jsp" %&gt; ... v době kompilace servletu z JSP vloží na toto místo jiný kód (aktualizuje se v době změny hlavního JSP  
&lt;jsp:include file="navigacni_pruh.jsp" flush="true" %&gt; ... v době požadavku JSP vloží na toto místo jiný statický kód  
&lt;jsp:plugin type="applet" code="applet.class" width="100" height="200" %&gt; ... vloží na toto místo applet  

### JSP XML Direktivy

&lt;%jsp:directive.page import="package.class,java.util.*" /&gt; ... naimportování třídy, která pak bude k dispozici
