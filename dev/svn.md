---
title: Subversion
---

## Externí odkazy

[Subversion](http://artis.imag.fr/~Xavier.Decoret/resources/svn/index.html)  
[Kniha Version Control with Subversion](http://svnbook.red-bean.com/)

`svn help` ... seznam příkazů SVN  
`svnadmin help` ... seznam příkazů SVNADMIN  

## Konfigurace SVN

`~/.subversion/config` ... globální nastavení proměnných klienta SVN  
`echo "diff-cmd = tkdiff" >> ~/.subversion/config` ... nastavení grafického diff programu  
`~/.subversion/server` ... globální nastavení pro server  

## SVN server

### Spuštění a konfigurace SVN serveru

`svnserve` ... spuštění SVN serveru, který nabízí SVN databázi na portu 3690  
`svnserve -d -r /svn` ... spustí SVN server jako démon, SVN repozitář je /svn  
WebDAV ... WebDAV poskytuje SVN repozitář přes protokol HTTP.  
`davfs2`, `fusedav` ... umožní na Linuxu připojit WebDAV repozitář jako souborový systém  
`$SVN/conf/passwd` ... definice uživatelů  
`$SVN/conf/svnserve.conf` ... konfigurace SVN serveru

### Vytvoření SVN repozitáře

`svnadmin create /home/user/projekt1` ... vytvoří databázi projektu v adresáři /home/user/projekt1  
`svn mkdir file:///home/user/projekt1/verze1` ... vytvoří adresář verze1 v /home/user/projekt1  
`svn import soubor file:///home/user/projekt1/verze1` ... naimportuje soubor do file:///home/user/projekt1/verze1  
`svnadmin create /home/user/projekt2` ... vytvoří databázi projektu v adresáři /home/user/projekt2  
`svn import adresar file:///home/user/projekt2/verze1` ... naimportuje adresář i s podadresáři do file:///home/user/projekt2/verze1  

### Konfigurace WebDAV

```txt
LoadModule dav_module         modules/mod_dav.so
LoadModule dav_svn_module     modules/mod_dav_svn.so
<Location /svn>

  DAV svn
  SVNParentPath D:/svn
</Location>
```

### Záloha a oprava SVN repozitáře

`svnadmin dump /svn > backup.svn.dumpfile` ... zazálohování SVN repozitáře do dump souboru  
`svnadmin load /svn < backup.svn.dumpfile` ... obnovení zálohovaného SVN repozitáře z dump souboru  
`svnadmin recover` ... opraví poškozený Berkeley DB SVN repozitář  

## SVN klient

### Získání kódu - checkout

`svn co file:///home/user/projekt2/verze1` ... (prvotní stažení projektu) vytvoří adresář verze1 a stáhne do něj vše z repozitáře file:///home/user/projekt2/verze1  
`svn checkout http://server/user/projekt1 .` ... vytvoří adresář projekt1 a stáhne do něj vše z repozitáře <http://server/user/projekt1> do aktuálního adresáře  
`svn co svn+ssh://1.2.3.4/project/a adresar` ... stáhne kompletní adresář project/a z SSH lokace (SVN serveru) do adresáře adresar (nikoli do project/a)  

### Listování, informace a porovnání objektů na lokále a v repozitáři

`svn ls file:///home/user/projekt2/verze1` ... vylistuje adresář v repozitáři  
`svn list --verbose file:///home/user/projekt1/verze1` ... vylistuje adresář v repozitáři i s detaily  
`svn status` ... porovná lokální verze a verze v repozitáři a napíše jejich status  

`svn diff` ... vypíše změny v souborech oproti repozitáři  
`svn diff soubor --diff-cmd tkdiff` ... grafické prohlížení změn  
`svn info readme.txt` ... informace o souboru readme.txt (revize atd.)  

### Aktualizace změn kódu a nahrání kódu do repozitáře

`svn commit soubor -m "komentar"` ... updatuje soubor na SVN serveru (který je nadefinovaný v .svn, vytvoří se pomocí checkout)  
`svn ci soubor -m "dalsi commit"` ... updatuje soubor na SVN serveru  
`svn add soubor` ... přidá do repozitáře soubor, který tam ještě neexistuje (repozitář je nadefinovaný v .svn, vytvoří se pomocí checkout)  
`svn mv A B` ... přesune soubor A na B (v podstatě udělá cp + rm)  
`svn rename A B` ... přejmenuje soubor A na B (stejné jako svn ren, svn move, svn mv)  

`svn resolve` ... vyřeší konflikty mezi lokální verzí a verzí v repozitáři  
`svn rm soubor` ... smaže soubor v repozitáři i na lokále  
`svn update` ... updatuje lokální soubory v aktuálním adresáři a podadresářích ze SVN serveru (data pro SVN server se čtou z .svn)  
`svn update -r 20` ... update lokální verze podle repozitáře na revizi č. 20  

### Vlastnosti souboru v SVN

`svn propset` ... nastaví vlastnosti pro jednotlivé soubory (například že se ignorují SVNkem, či keywords - doplnění textu místo $promenne$, např. $id$)  
`svn propget install.txt` ... ukáže vlastnosti u souboru install.txt  
`svn proplist *` ... vylistuje proměnné k určitým objektům, například ke všem souborům  

### Vytvoření TAGu z TRUNK větve

```bash
cd /path/to/project
svn mkdir tags
svn copy trunk/ tags/before-change
svn commit -m "Tagged version before switching to Qt" tags/
cd /tmp/
svn checkout file:///home/user/svn/project/tags/before-change
```
