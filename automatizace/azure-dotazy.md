---
title: azure-dotazy
---

## Query Language

Log Analytics Query Language (dotazovací jazyk Log Analytics) používá Kusto Query Language – dotazy podobné SQL v režimu pouze pro čtení, určené k analýze dat.

[Školení KQL](https://www.pluralsight.com/courses/kusto-query-language-kql-from-scratch)  
[MS Demo na KQL v Log Analytics](http://aka.ms/LADemo)  
[MS demo AI Analytics](https://aka.ms/AIAnalyticsDemo)  
[MS demo KQL ve Windows Defender Advanced Threat Protection](https://aka.ms/WinDefATP)  

## Logy

[Log analytics query language](https://docs.microsoft.com/en-us/azure/log-analytics/log-analytics-queries)

Event | where EventLevelName == "Error" | summarize count() by Source, Computer  

search in (Updates) "error" .. hledá v tabulce Updates záznamy, ve kterých je řetězec „error“

### Event logy

```ps1
AzureActivity
| where ResourceProvider == "Microsoft.Automation"
// Oql: Type=AzureActivity ResourceProvider == "Microsoft.Automation" // Settings: {NAV: True} // WorkspaceId: {00000000-0000-0000-0000-000000000000} // Version: 0.1.91
| where OperationName == "Create or Update an Azure Automation schedule asset"
| where Resource  contains "STG"  
```

### Application Insights

```ps1
requests |
where resultCode startswith "40" |
where timestamp >= datetime(2018-12-06T00:00Z) |
where cloud_RoleInstance contains "webasia1" |
where name contains "GET aplikace/Index" |
summarize count(itemCount) by name |
order by count_itemCount  
```

```ps1
requests
| extend diagnosticsParsedUrl = parseurl(url)
| where name contains "OPTIONS" 
| where resultCode == "500" 
| where timestamp > ago(6d)
| where diagnosticsParsedUrl['Path'] == "/system/ajax/"
| extend d=parse_json(customDimensions)
| extend agent=tostring(d["ClientApplication"]) 
| distinct agent, name, timestamp | summarize count() by agent 
```

`tostring()` je potřeba použít při rozbalování objektu, jinak se zobrazí hláška `Please use an explicit cast as grouping by a 'dynamic' type is not supported.`
