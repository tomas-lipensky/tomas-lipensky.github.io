---
title: Oracle Data Integrator
---

## Externí odkazy

<http://technet.oracle.com>  
<http://metalink.oracle.com>  
[ODI na wiki](http://en.wikipedia.org/wiki/Oracle_Data_Integrator)

## Popis

ODI je z produktové řady Oracle Fusion Middleware, která slouží na vytváření datových skladů a ETL transformací pro integraci dat a BI.
Pro svůj běh potřebuje repozitář instance, který se vytváří pomocí [RCU](../sw/rcu.html).
Jedna možnost je instalovat standalone agent a standalone klienta na editaci datového skladu a ETL procesu.
Další možnost je nainstalovat J2EE verzi ODI a zaintegrovat do WLC nebo do WAS, všechna konfigurace se pak provádí browserem.

## Příkazy Standalone ODI

`reposinst.sh` ... příkaz na vytvoření repozitáře OWB na OracleDB.  
.agent.sh -PORT-7010 -NAME-EduAgentss

### Příkazy J2EE ODI

startManagedWeblogic.sh odiserver1

### URL J2EE agenta

`http://IP:PORT/odiconsole/`
