---
title: win-registry.html
---

## WER dumpy

[Windows Error Reporting](https://docs.microsoft.com/en-us/windows/desktop/wer/collecting-user-mode-dumps) dump je otisk procesu v okamžiku jeho zhroucení (.NET aplikace)

HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps  
DumpFolder (REG_EXPAND_SZ) = %LOCALAPPDATA%\CrashDumps ... cesta kam se ukládají WER dumpy  
DumpCount (REG_DWORD) = 10 ... Počet dumpů ukládaných v adresáři  
DumpType (REG_DWORD) = 1 ... typ dumpu = 0 custom, 1 mini, 2 full  
CustomDumpFlags (REG_DWORD) = MiniDumpWithDataSegs | MiniDumpWithUnloadedModules | MiniDumpWithProcessThreadData. ... specifické volby pro dump
