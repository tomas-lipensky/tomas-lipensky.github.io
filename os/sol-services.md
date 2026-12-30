---
title: Solaris – Služby
---

## Tisk

Start:
`/usr/lib/lp/lpsched`
Stop:
`/usr/lib/lp/lpshut`
`admintool` ... nastavení tiskových služeb
`lpadmin` ... přidá, odebere, změní, ukáže tiskárnu, tiskovou frontu
`enable`, `disable` ... povolí/zakáže řazení do fronty
`lpstat` ... status tiskové fronty
`cancel`, `lprm` ... zruší tiskovou úlohu
`lp`, `lpr` ... tisk

## Audit

**status:**
`ps -ef | grep auditd`
**Ostatní**
`audit` ... zapne/vypne auditing, restartuje démona, zapíše audit log soubor do jiného souboru
`auditreduce` ... spojí audit log soubory
`praudit` ... převede binární kód log souborů do čitelného kódu
