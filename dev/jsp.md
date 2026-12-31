---
title: Java Servlet Pages
---

## Odkazy

[JAVA API Docs](http://docs.oracle.com/javaee/6/api/index.html) on Oracle  
[JAVA](java.html)  

## HTML - Skriptovací značky

Jsou jednotlivé příkazy, je k dispozici [8 objektů](http://www.tutorialspoint.com/jsp/jsp_implicit_objects.htm)

`<%=` [`request`](http://www.roseindia.net/jsp/requestobjectinjsp.shtml)`.getParameter ("title") %>` ... vypíše GET parametr "title"  
`<%= request.getRemoteHost () %>` ... vypíše počítač klienta  
`<%=` [`response`](http://www.exforsys.com/tutorials/jsp/jsp-response-object.html)`.setContentType ("text/plain") %>` ... odpověď bude prostý text  
`<%=` [`session`](http://www.exforsys.com/tutorials/jsp/jsp-implicit-and-session-objects.html)`.getId ("title") %>` ... vypíše id sezení  
`<%= new java.util.Date() %>` ... vypíše čas  
`<%= out.println ("ahoj") %>` ... vypíše ahoj  
`<%=` [`config`](http://docs.oracle.com/javaee/6/api/javax/servlet/ServletConfig.html)`.getInitParameter("hello");%>` ... získá parametr hello z web.xml  

### JSP XML Skriptovací značky

V xml dokumentech se nepoužívá `<%` a `%>` ale `<`[`jsp:expression`](http://www.roseindia.net/jsp/xml-xhtml-jsp.shtml)`>` a `</jsp:expression>`

`<jsp:expression> request.getParameter ("title") </jsp:expression>`

### JSP HTML Skriptlety

Jsou části kódu, které se vkládají do zkompilovaného servletu z JSP

`<% String queryData = request.getQueryString();`  
`<% if (pravda) { %> ahoj <% } %>` ... vypíše ahoj, pokud proměnná pravda je pravdivá  
`out.println ("Attached GET data: " + queryData); %>` ... skriptlet, který vypíše připojené GET data  
`<jsp:scriptlet> if (Math.random() < 0.5) { </jsp:scriptlet> MENŠÍ <jsp:scriptlet> } </jsp:scriptlet>` ... skriptlet, který podmínně vypíše MENŠÍ  

### JSP XML Skriptlety

Vkládají se do dvojic `<jsp:scriptlet>` a `</jsp:scriptlet>`

`<% String queryData = request.getQueryString();`  
`out.println ("Attached GET data: " + queryData); %>` ... skriptlet, který vypíše připojené GET data  
`<jsp:scriptlet> if (Math.random() < 0.5) { </jsp:scriptlet> MENŠÍ <jsp:scriptlet> } </jsp:scriptlet>` ... skriptlet, který podmínně vypíše MENŠÍ  

### JSP HTML Deklarace

Jsou části kódu, které se dávají do hlavního těla třídy servletu (mimo jspService, něco jako do init u skriptletu)

`<%! private int accessCount = 0; !>` ... vytvoří proměnnou  

### JSP XML Deklarace

Vkládají se mezi `<jsp:declaration>` a `</jsp:declaration>`

### JSP HTML Direktivy

`<%@ page import="package.class,java.util.*" %>` ... naimportování třídy, která pak bude k dispozici  
`<%@ page contentType="text/plain" %>` ... volba typu Content-Type (to samé jako třída response.setContentType)  
`<%@ page contentType="application/vnd.ms-excel" %>` ... volba typu Content-Type (to samé jako třída response.setContentType)  
`<%@ page isThreadSafe="true" %>` ... JSP pojede v single thread módu  
`<%@ page session="false" %>` ... znemožní použití session (sezení)  
`<%@ page buffer="32kb" %>` ... nastaví velikost vyrovnávací paměti na 32kb - požadavek se odešle uživateli, až bude mít 32 kb  
`<%@ page autoflush="true" %>` ... vyrovnávací paměť (buffer) se automaticky vyprázdní, dojde-li k přetečení (jinak výjimka)  
`<%@ page info="Info o tomto JSP" %>` ... text, který se vyvolá třídou getServletInfo  
`<%@ page import="package.class,java.util.*" %>` ... naimportování třídy, která pak bude k dispozici  
`<%@ page errorPage="chyba_zpracovani.html" %>` ... v případě neošetřené výjimky se zobrazí nadefinovaná stránka  
`<%@ page isErrorPage="true" %>` ... tato stránka se chová jako chybová (je stránkou, na kterou odkazuje errorPage, výjimka se zobrazí pomocí JSP značky "exception", nebo třídou skriptletem exception.printStackTrace (new PrintWriter(out));  
`<%@ include file="navigacni_pruh.jsp" %>` ... v době kompilace servletu z JSP vloží na toto místo jiný kód (aktualizuje se v době změny hlavního JSP)  
`<jsp:include file="navigacni_pruh.jsp" flush="true" %>` ... v době požadavku JSP vloží na toto místo jiný statický kód  
`<jsp:plugin type="applet" code="applet.class" width="100" height="200" %>` ... vloží na toto místo applet  

### JSP XML Direktivy

`<%jsp:directive.page import="package.class,java.util.*" />` ... naimportování třídy, která pak bude k dispozici
