---
title: pac
---

[https://findproxyforurl.com/pac-functions/](https://findproxyforurl.com/pac-functions/)

## Funkce

if (shExpMatch(host, "*.local")) ... když je host roven regulárnímu výrazu  
if (dnsDomainIs(host, "google.com") || dnsDomainIs(host, "www.google.com")) ... když je doména jedna z následujících  
if (isInNet(dnsResolve(host), "172.16.0.0", "255.240.0.0")) ... když je cíl v následující síti  
if (!isInNet(myIpAddress(), "10.10.1.0", "255.255.255.0")) ... když moje adresa NENÍ v následující síti  

return "PROXY proxy1.example.com:8080"; ... použije se proxy  
else return "DIRECT" ... nepoužije se proxy
