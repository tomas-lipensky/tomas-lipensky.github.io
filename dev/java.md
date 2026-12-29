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

`javac hello.java` ... zkompiluje zdrojový kód hello.java do hello.class  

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

`char x;` ... (Character) Unicode znak, 2 bajty  
`byte znak='a';` ... (Byte) bajt, -128 - 127  
`short x;` ... krátké číslo, 2 bajty -32768 - 32767  

`int x;` ... integer, celé číslo, 4 bajty -2.147.483.648 - 2.147.483.647  
`long x;` ... celé velké číslo, 8 bajtů, -9.223.372.036.854.775.808 až 9.223.372.036.854.775.807  
`float r = 125.36f;` ... reálné číslo, 4 bajty, -1.4*10^-45 - 3.4*10^38  
`double r;` ... reálné dvojnásobné číslo, 8 bajtů, 4.9*10^-324 - 1.7*10^308  
`boolean b;` ... 0, 1 - lež/pravda  
`x = (int)8.2` ... konverze na celé číslo  
`final float Pi=3.14;` ... definice konstanty (nelze měnit)  

## Operátory

`(, )` ... seskupování (priorita 16)  
`A++ (--)` ... A=A+1 (priorita 15)  
`*, /, %` ... matematické operace * a /, modulo (priorita 14)  
`+, -` ... matematické operace + a - (priorita 13)  
`=` ... přiřazení (priorita 3)  
`A+=B, [*=, -=, /=]` ... A=A+B (priorita 3)  
`A==3 [!=]` ... A je (není) rovno 3 (priorita 10)  
`A<=3 (>=,<,>)` ... A je větší nebo rovno (menší nebo rovno, větší, menší) (priorita 11)  

`!A` ... negace výroku A, výsledek je výrok (priorita 15)  
`A<<1, >>, >>>` ... bitový posun o jednu pozici doleva u proměnné A, doprava se zachováním znaménka, doprava (priorita 12)  
`A && B` ... platí výrok A a zároveň B (priorita 6)  
`A || B` ... platí výrok A nebo B (priorita 5)  
`A & B` ... bitová operace AND: 1100 & 1001 = 1000 (priorita 9)  

`A ^ B` ... bitová operace XOR: 1100 ^ 1001 = 0101 (priorita 8)  
`A | B` ... bitová operace OR: 1100 | 1001 = 1101 (priorita 7)  

## Podmínky, cykly

if (podmínka) {} else {}  
(podmínka) ? příkazy_pokud_pravda : příkazy_pokud_lež;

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

for (počítadlo;podmínka;změna_počítadla) {}  

while (podmínka) {}  
`continue;` ... přeskočí zbytek cyklu while či for a vrátí se na začátek k vyhodnocení podmínky  
`break;` ... vyskočí z cyklu for nebo while  

## Třídy, objekty, funkce

Definice třídy: cat trida.java

```java
public class trida {
int a; }
```

Deklarace objektu třídy pokus: cat pokus.java

```java
public class pokus {
  public static void main {
    trida A = new trida();
    A.a = 1;
    System.Out.Println(A.a);
  }
}
```

Třídy mohou obsahovat i funkce, které umějí pracovat s proměnnými v objektu dané třídy:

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

Deklarace objektu třídy pokus: cat pokus.java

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

`Integer.toString(12)` ... převede celočíselnou hodnotu na string  

`Math.Random()` ... vygeneruje pseudonáhodné číslo  
(int)[^1]

[^1]: `Math.random()*6+1` ... převede reálné náhodné číslo na celočíselné  

## Příklady

## Hello.java

```java
class hello {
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
aplet appletHello.class není podporován prohlížečem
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
