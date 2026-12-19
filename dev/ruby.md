---
title: RUBY
---

## Externí odkazy

[abclinuxu: Ruby pro začátečníky](http://www.abclinuxu.cz/clanky/programovani/ruby-pro-zacatecniky-8-soubory-vyjimky-kontakt-s-os)  

## Proměnné

url = node['repo_url'] + "tsm-client/install/" + version ... spojování řetězců  
localfilepath = "#{Chef::Config['file_cache_path']}/#{filename}" ... tvoření řetězců  
PROMENNA.to_s ... převedení proměnné do řetězce  
promenna.inspet ... vytvoří dump proměnné – převede proměnnou včetně celé struktury na text  
promenna.nil? ... true, pokud proměnná není definovaná nebo je nil  

## Operátory

| |, &amp;&amp; ... logické operátory AND a OR  
|  --- |
and, or ... operátory pro logické řízení programu  

### String

promenna.empty? ... true, pokud se jedná o prázdný řetězec ''  
promenna.strip ... ořízne bílé znaky na začátku řetězce  

### Array

promenna.empty? ... true, pokud jde o prázdné pole []  

### Hash

promenna.keys ... převede hash na pole klíčů  
promenna.values ... převede hash na pole hodnot  
promenna.traverse{ |k, v| [k.downcase, v]} ... převede hash na hash, ve kterém transformuje klíče na malá písmena  
promenna.key({"klient" => "280"}) ... vrátí klíč, jehož hodnota v hashi je rovna 280  
promenna.key?("klic") ... true, pokud klíč „klic“ existuje  

## Cykly, podmínky

příkaz if node['platform_family'] == 'rhel' ... podmínka  
if node.attribute?('override_domain_name')\\else\\end\\ ... if-else podmínka  
unless () {} ... místo if not  
case promenna\\ when 'hodnota'\\else\\end \\ ... case podmínka  
node['dhs_ucdagent'].each do |key, value|\\ send(key, value)\\  end\\ .... for each  

## Vstup a výstup

puts "OK:  #{checkOriginalInstallationDate}" ... výstup na standardní výstup  
file = [File](http://ruby-doc.org/core-2.3.1/File.html).open("/tmp/some_file", "w") { |file| file.write("your text") }... zápis do souboru včetně jeho uzavření.  
file.close ...  uzavření souboru

## Testy

::[File](http://ruby-doc.org/core-2.3.1/File.html).exist?('/var/www/html/login.php') ... true, pokud soubor existuje, součást třídy [File](http://ruby-doc.org/core-2.3.1/File.html)  

## Blok a výjimky

```ruby
begin  
  příkazy  
  raise 'chyba' # vyvolá výjimku  
rescue Exception => e  
  puts e.message # zobrazí text výjimky – chyba  
  puts e.backtrace.join("\n") # vypíše podrobnosti o chybě včetně řádku  
  příkazy  
  retry # zkusí znovu blok, který selhal  
end
```

## Moduly

require 'chef/win32/version' ... načtení externího modulu  

## Různé funkce

Time.now.strftime('%Y%m%d%H%M%S%L') ... čas v přesném formátu
