# DLQ

[DLQ](https://docs.dynatrace.com/docs/discover-dynatrace/references/dynatrace-query-language) jazyk pro vytváření hledacích dotazů v databázi logů  
příklad výpisu logu pomocí DLQ:

```txt
textfetch logs, from:now() - 1h, to:now() 
| filter content.environment == "PROD" 
| filter `content.service-name` == "služba" 
| sort timestamp desc
```
