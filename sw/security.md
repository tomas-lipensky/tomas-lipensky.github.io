---
title: Security
---

## Externí odkazy

[Let's Encrypt](https://letsencrypt.org) – autorita vydávající SSL/TLS certifikáty zdarma  
[MD5 online decryptor](http://www.hashkiller.co.uk/md5-decrypter.aspx) na jednoduchá hesla  
[SHA-1 online decryptor](http://www.hashkiller.co.uk/sha1-decrypter.aspx) na jednoduchá hesla  
[Mozilla wiki – security part](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/NSS)  
[Články o bezpečnosti](https://www.imperialviolet.org/)  
[RHEL 6.8. Security guide](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/6/pdf/Security_Guide/Red_Hat_Enterprise_Linux-6-Security_Guide-en-US.pdf)  
[Seznam bezpečnostních děr](http://www.cvedetails.com/cve/2014-0224)  
[https://www.ssllabs.com/ssltest/analyze.html](https://www.ssllabs.com/ssltest/analyze.html) ... otestování šifrování SSL/TLS pro zadanou doménu, parametry nastavení  

## SSL/TLS Klíče

Privátní klíč se používá k rozkódování textu. Veřejný klíč se používá k zakódování textu. Podepsané certifikáty se generují na
serveru služby, poté se vyexportuje CSR (certificate signing request) a odešle se CA (Certifikační autoritě) k ověření (zapsání
do databáze klíčů v CA databázi). Poté autorita odešle ověřený veřejný klíč spolu s ověřeným podpisem autority. CA bývá buď kořenová,
důvěryhodná, nebo intermediate – zřetězená – CA ověřená kořenovou CA, nebo CA co byla zřetězená ověřená kořenovou CA.
**Revokace** – revokovaný certifikát je vydaný certifikát, který se zneplatní. Klient musí kontrolovat, zda je certifikát revokovaný. Lze ověřit pomocí čísla certifikátu, např:  
`curl http://crl3.digicert.com/DigicertSHA2SecureServerCA-1.crl | openssl crl -inform DER -noout -text|less ` 
`curl http://crl4.digicert.com/DigicertSHA2SecureServerCA-1.crl | openssl crl -inform DER -noout -text|less`  

## Klíčenky:

`KEY.sth` ... Stash soubor – soubor, kde je zakódováno heslo k privátním klíčům v kdb  
`KEY.kdb` ... Key DataBase – databáze SSL klíčů – public i private klíče  
`keystore.jks` ... Java Keystore  
`keystore.p12` ... Klíčenka ve formátu PKCS12  

## Typy kódování

DER ... Distinguished Encoding Rules ... binární forma  
PEM ... Privacy Enhanced Mail = certifikát v base64 podobě a uzavřený -----BEGIN xxx----- a -----END xxx-----  
PKCS12 neboli PFX ... binární formát pro ukládání více klíčů, či certifikátů chráněné heslem  

## Typy souborů

`key.csr` ... Certificate Signing Request – žádost o certifikaci certifikátu  
`key.key` ... Private key  
`key.crt` ... certifikát v textové podobě PEM nebo v binární podobě DER  
`key.cer` ... certifikát v textové podobě, PEM nebo v binární podobě DER  
`key.pem` ... certifikát v PEM kódování (X.509) v base64/ASCII podobě  
`key.der` ... certifikát v binární podobě zakódovaný pomocí DER  
`keystore.p12` ... klíčenka s certifikáty a klíči v PKCS#12  
`keystore.pfx` ... klíčenka s certifikáty a klíči v PKCS#12  
`.p7b`, `.p7c` ... PKCS#7 – zakódováno v base64/ASCII podobě  

## Práce s SSL klíči – GS Kit

[`gsk7cmd`](http://publib.boulder.ibm.com/infocenter/wmqv6/v6r0/index.jsp?topic=/com.ibm.mq.amqzag.doc/fa16160_.htm) `-cert -import -db /tmp/key1.kdb -target /tmp/key2.kdb -pw HESLO1 -target_pw HESLO2 -label JMENO_V_KDB1 -new_label JMENO_V_KDB2` ... import certifikátu JMENO_V_KDB1 z KDB1 do KDB2  
`gsk7cmd -cert -extract -db /tmp/key.kdb -pw HESLO -label POPIS -target /tmp/key.cer` ... export certifikátu z KDB  
`gsk7cmd -cert -list -db /tmp/key.kdb -pw HESLO` ... seznam certifikátů v KDB  
`gsk7cmd -cert -details -db /tmp/key.kdb -pw HESLO -label JMENO_CERTIFIKATU` ... info o certifikátu JMENO_CERTIFIKATU v KDB

## Práce s SSL klíči – ikeyman

## Práce s klíči pomocí keytool

`keytool -genkey -alias mydomain -keyalg RSA -keystore keystore.jks -keysize 2048` ... vygeneruje dvojici klíčů v klíčence – RSA o velikosti 2048  
`keytool -certreq -alias mydomain -keystore keystore.jks -file mydomain.csr` ... vytvoří z klíče žádost o ověření CA  
`keytool -import -trustcacerts -alias root -file Thawte.crt -keystore keystore.jks` ... naimportuje zřetězený, kořenový, nebo ověřený certifikát  
`keytool -printcert -v -file mydomain.crt` ... ověří certifikát  
`keytool -list -v -keystore keystore.jks` ... vypíše seznam certifikátů v klíčence  

## Práce s openssl

[Užitečné příklady openssl příkazů](https://www.sslshopper.com/article-most-common-openssl-commands.html)  

`openssl s_client -showcerts -connect www.domain.com:443 -servername domena.com` ... stáhne a ukáže SSL/TLS certifikát z HTTPS serveru a naváže SSL komunikaci, pomocí SNI požádá o certifikát k domena.com  
`openssl s_client -showcerts -cert cert.cer -key cert.key -connect www.domain.com:443` ... jako předtím, ale používá zadaný klientský klíč  
`echo n | openssl s_client -showcerts -connect www.domain.com:443 | openssl x509 -text` ... ukáže všechny záznamy o certifikátu, včetně expirace  

`openssl genrsa -out server.key 2048` ... vytvoření privátního klíče  
`openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -sha256 -days 365 -nodes` ... interaktivní generování self-signed veřejného klíče pro HTTPS komunikaci, nodes – nekóduje privátní klíč  
`openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt` ... generování self-signed veřejného klíče pro HTTPS komunikaci z Certificate requestu  
`openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.crt -sha256 -days 3650 -nodes -subj "/C=XX/ST=StateName/L=CityName/O=CompanyName/OU=CompanySectionName/CN=CommonNameOrHostname"` ... vstupy z příkazové řádky  
`openssl req -new -key domena.key -out domena.csr -sha256 -subj "/C=CZ/L=Brno/O=Firma a.s./OU=tym/emailAddress=email@email.cz/CN=domena.cz" -addext "subjectAltName = DNS:domena1.cz,DNS:domena2"` ... CSR s Alternate names  
`openssl req -key dummy.key -new -out a.csr` ... generování CSR z klíče  
`openssl req -text -noout -verify -in CSR.csr` ... informace o CSR  
`openssl x509 -in lipensky.cz.pem -text -noout` ... informace o klíči acs.qacafe.com.pem v textové podobě  
`openssl x509 -in root_ca.cer -inform DER -out root_ca.pem` ... konverze z DER formátu do PEM  

`cat clientcert.pem trusted_ca.pem root_ca.pem >> clientcertchain.pem` ... vytvoří certifikační řetězec (certification chain)  

`openssl pkcs12 -info -in a.pfx` ... informace o certifikátu  
`openssl pkcs12 -info -password pass:HESLO -passout pass:HESLO -in a.pfx` ... informace o certifikátu, použití hesla  
`openssl pkcs12 -export -in lipensky.cz.crt -inkey lipensky.cz.key -out lipensky.cz.p12` ... vytvoření P12 klíčenky  
`openssl pkcs12 -in certificate.p12 -out clientcert.pem -nodes -clcerts` ... export certifikátů z p12 klíčenky  
`openssl pkcs12 -export -in clientcertchain.pem -out clientcertchain.pfx` ... vytvoření/přidání certifikátů do p12/pfx klíčenky  
`openssl pkcs7 -print_certs -in certificate.cer -out certificate.crt` ... konverze certifikátu do jiného kódování  
`openssl pkcs7 -print_certs -in old.p7b -out new.crt` ... konverze certifikátu p7b na crt  

### RSA

`openssl genrsa -des3 -out server.key 1024` ... generování privátního RSA klíče, délka 1024 bitů, kódování DES  
`openssl req -new -key server.key -out server.csr` ... generování CSR (žádosti o ověření) z privátního klíče  
`openssl rsa -in privateKey.key -check` ... kontrola RSA klíče, jestli je validní  
`cp server.key server.key.org; openssl rsa -in server.key.org -out server.key` ... odstranění passphrase z klíče  
`openssl rsa -in server.key -text > private.pem` ... konverze privátního klíče z KEY do PEM  

## Analýza HTTPS toku

V prohlížeči lze vidět obsah HTTPS komunikace pomocí pluginu jako FireBug, Developer Tool apod. (klávesa F12)

Externally lze šifrovanou komunikaci analyzovat pomocí flow capture nástrojů (Wireshark, tcpdump, ssldump), ale je vidět pouze proces komunikace – hello fáze, apod.

Aby bylo možné komunikaci rozšifrovat, je nutné vědět privátní klíč. Ten se musí naimportovat do flow capture nástroje ([ssldump](http://packetpushers.net/using-ssldump-decode-ssltls-packets/), Wireshark) a ten pak umí zobrazit obsah komunikace

#### Firefox

Z Firefoxu lze privátní klíč získat následující [procedurou](https://jimshaver.net/2015/02/11/decrypting-tls-browser-traffic-with-wireshark-the-easy-way/):  
Linux, macOS: `export SSLKEYLOGFILE=~/path/to/sslkeylog.log`  
Windows: Computer properties > System Properties > Advanced system settings > Environment Variables > add new value "SSLKEYLOGFILE" with the path.  
restartujte Firefox s touto proměnnou.

#### JVM

Je potřeba stáhnout agenta [jSSLKeyLog](http://jsslkeylog.sourceforge.net/) a spustit JVM s -javaagent parametrem

#### Wireshark

V Wiresharku: Edit > Preferences > Protocols > SSL > (Pre)-Master Secret log filename > vložit nastavenou cestu

Další možnost je analýza toku přes proxy, viz více na [http://stackoverflow.com/questions/516323/https-connections-over-proxy-servers](http://stackoverflow.com/questions/516323/https-connections-over-proxy-servers) a [http://wiki.squid-cache.org/Features/SslBump](http://wiki.squid-cache.org/Features/SslBump).

Seznam TCP tracerů:  
tcpdump  
[ssldump](http://packetpushers.net/using-ssldump-decode-ssltls-packets/)  
wireshark  

## ssh

`ssh-keygen -f id_rsa -p` ... změna passphrase

## gpg

`gpg -k` ... seznam klíčů  
`gpg --output public.pgp --armor --export username@email` ... exportování veřejného klíče  
`gpg --output private.pgp --armor --export-secret-key username@email` ... exportování soukromého klíče  
`gpg --import my-key.asc` ... import klíče  
`cat soubor | gpg --decrypt` ... rozkódování  
