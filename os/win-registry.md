---
title: win-registry
---

## Práce s registry

regedit.exe  
reg query "HKLM\Software\Microsoft\Windows NT\CurrentVersion\Image File Execution Options" /v GlobalFlag /s  

## WER dumpy

[Windows Error Reporting](https://docs.microsoft.com/en-us/windows/desktop/wer/collecting-user-mode-dumps) dump je otisk procesu v okamžiku jeho zhroucení (.NET aplikace)

### WER - HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps

`DumpFolder (REG_EXPAND_SZ) = %LOCALAPPDATA%\CrashDumps` ... cesta, kam se ukládají WER dumpy  
`DumpCount (REG_DWORD) = 10` ... počet dumpů ukládaných v adresáři  
`DumpType (REG_DWORD) = 1` ... typ dumpu = 0 custom, 1 mini, 2 full  
`CustomDumpFlags (REG_DWORD) = MiniDumpWithDataSegs | MiniDumpWithUnloadedModules | MiniDumpWithProcessThreadData` ... specifické volby pro dump  

### IFEO – HKLM\Software\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\calc.exe

`"Debugger"="vsjitdebugger.exe"` ... spustí tento debugger současně s programem  
`GlobalFlag` ... specifické debug parametry k programu
