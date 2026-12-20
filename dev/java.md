---
title: Java
---

[Java Virtual Machine (JVM)](../sw/java.html) obecně  
[J2EE](../www/j2ee.html) vývoj  

## Externí odkazy

[Java 1.5 API](http://download.oracle.com/javase/1.5.0/docs/api/)  
[java.cz](http://java.cz)  

## Typy souborů

### .java

javac hello.java ... zkompiluje zdrojový kód hello.java do hello.class  

`javadoc` ... dokumentace k Javě  

### .class

`java hello` ... spustí hello.class v JVM (Java Virtual Machine)  
`appletviewer apHello.htm` ... prohlížeč appletů  
`javap hello.class` ... dekompilace .class do .java  
`jdb` ... debugger  

### .jar

`java -jar Archiv.jar` ... spustí program v archivu Archiv.jar  

`jar cvf Archiv.jar *.class` ... vytvoří jar archiv (Java Archiv)  
`jar tvf Archiv.jar` ... otestuje jar archiv (Java Archiv)  
`jar xvf Archiv.jar` ... rozbalí Archiv.jar  
`unzip -t Archiv.jar` ... otestuje JAR zabalený zipem  

## Proměnné

char x; ... (Character) Unicode znak, 2 bajty  
byte znak='a'; ... (Byte) bajt, -128 - 127  
short x; ... krátké číslo, 2 bajty -32768 - 32767  

int x; ... integer, celé číslo, 4 bajty -2.147.483.648 - 2.147.483.647  
long x; ... celé velké číslo, 8 bajtů, -9.223.372.036.854.775.808 &#341; 9.223.372.036.854.775.807  
float r = 125.36f; ... reálné číslo, 4 bajty, -1.4*10^-45 - 3.4*10^38  
double r; ... reálné dvojnásobné číslo, 8 bajtů, 4.9*10^-324 - 1.7*10^308  
boolean b; ... 0, 1 - lež/pravda  
x = (int)8.2 ... konverze na celé číslo  
final float Pi=3.14; ... definice konstanty (nelze měnit)  

## Operatory

(, ) ... seskupovani (priorita 16)  
A++ [--) ... A=A+1 (priorita 15)  
*, /, % ... matematické operace * a /, modulo (priorita 14)  
+, - ... matematické operace + a - (priorita 13)  
= ... prirazeni (priorita 3)  
A+=B, [*=, -=, /=] ... A=A+B (priorita 3)  
A==3 [!=] ... A je (neni) rovno 3 (priorita 10)  
A&lt;=3 (&gt;=,&lt;,&gt;) ... A je vetsi rovno (mensi rovno, vetsi, mensi) (priorita 11)  

!A ... Negace vyroku A, vysledek vyrok (priorita 15)  
A&lt&lt1, &gt;&gt;, &gt;&gt;&gt; ... bitovy posun o jednu pozici do leva u promenne A, do prava se zachovanim znamenka, do prava (priorita 12)  
A && B ... plati vyrok A a zarovan B (priorita 6)  
A || B ... plati vyrok A a nebo B (priorita 5)  
A & B ... bitova operace a 1100 & 1001 = 1000 (priorita 9)  

A ^ B ... bitova operace nebo 1100 & 1001 = 1101 (priorita 8)  
A | B ... bitova operace XOR 1100 & 1001 = 0101 (priorita 7)  

## Podminky, cykly

if (podminka) {} else {}  
(podminka) ? příkazy_pokua_pravda : příkazy_pokud_lez;

```java
switch (promenna) {
case hodnota1 :
  příkazy
  break;
case hodnota2 :
  příkazy
  break;
default: 
  příkazy
  break;
}
```

for (pocitadlo;podminka;zmena_pocitadla) {}  

while (podminka) {}  
continue; ... Preskoci zbytek cyklu while, ci for a vrati se na začátek na vyhodnocovani podminky  
break; ... Vyskoci z cyklu for nebo while  

## Tridy, objekty, funkce

Definice tridy: cat trida.java

```java
public class trida {
int a; }
```

Deklarace objektu tridy pokus: cat pokus.java

```java
public class pokus {
  public static void main {
    trida A = new trida();
    A.a = 1;
    System.Out.Println(A.a);
  }
}
```

Tridy mohou obsahovat i funkce, ktere umi pracovat s promennymy v objektu danne tridy:

```java
public class trida {
    public int a;
    public trida (int a) {
      this.a = a; }
    public trida () {
      this (1); }
    public zdvoj () {
      a *= 2; }
}
```

Deklarace objektu tridy pokus: cat pokus.java

```java
public class pokus {
  public static void main {
    trida A = new trida(2);
    A.zdvoj();
    System.Out.Println(A.a);
  }
}
```

## Funkce

Integer.toString(12) ... prevede celociselnou hodnotu na string  

Math.Random() ... Vygeneruje pseudonahodne cislo  
(int)[^1]

[^1]: Math.random()*6+1 ... prevede realne nahodne cislo na celociselne  

## Příklady

## Hello.java

```java
class hello (
  public static void main (String[] args){
    System.out.println("Hello World");
  }
}
```

## apppletHello.java

```java
import java.awt.*;
public class apHello extends java.applet.Applet {
   public void init (){
  add(new Label("Hello World"));
   }
}
```

## appletHello.htm

```html
&lt;BODY&gt;
&lt;APPLET code="appletHello.class" width="100" height="30" align="left"&gt;
aplet appletHello.class není podporovan prohlizecem
&lt;/APPLET&gt;
&lt;/BODY&gt;
&lt;/HTML&gt;
```

## servletHello.java

```java
import javax.servlet.*;
import javax.servlet.http.*;
import java.io.*

public class servletHello extends HttpServlet {
   public void doGet (HttpServletRequest request, HttpServletResponse resopnse) throws IOException {
  PrintWriter out = response.getWriter();
        java.util.Date today = new java.util.Date();
        out.println("<http><body>Hello, now it is" + today + "</body></html>");
   }
}
```

%javac -classpath $PATH_TO_TOMCAT/common/lib/servlet-api.jar -d classes servletHello.java

==WEB-INF/web.xml==

```xml
&lt;?xml version="1.0" encoding="ISO-8859-1" ?&gt;
&lt;web-app xmlns="http://java.sun.com/xml/ns/j2ee" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://java.sun.com/xml/ns/j2ee http://java.sun.com/xml/ns/j2ee/web-app_2_4.xsd" version="2.4"&gt;
&lt;servlet&gt;
  &lt;servlet-name&gt;Servlet Hello&lt;/servlet-name&gt;

  &lt;servlet-class&gt;servletHello&lt;/servlet-class&gt;
&lt;/servlet&gt;

&lt;servlet-mapping&gt;
  &lt;servlet-name&gt;Servlet Hello&lt;/servlet-name&gt;
  &lt;url-pattern&gt;/hello&lt;/url-pattern&gt;

&lt;/servlet-mapping&gt;
&lt;/web-app&gt;
```

==time.jsp==

```html
&lt;html&gt;
&lt;body&gt;
Hello, now it is &lt;%= new java.util.Date() %&gt;
&lt;/body&gt;

let-mapping&gt;
&lt;/html&gt;
```
