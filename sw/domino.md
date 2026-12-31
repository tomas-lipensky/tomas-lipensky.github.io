---
title: Lotus Notes
---

[IBM Collaboration Solutions (Lotus)](http://www.ibm.com/developerworks/lotus/documentation/) on IBM DeveloperWorks  
IBM Lotus Domino Messaging Server, IBM Lotus Domino Enterprise Server  
IBM Lotus Domino Designer  
IBM Lotus Domino Administrator  

## Lotus Notes Client

### Externí odkazy

[NSF viewers](http://www.giveawayoftheday.com/lotus+nsf+viewer+freeware/)  
[NSF Viewers2](http://nsf-file-viewer.qarchive.org/)  
Soubory [nsf](http://www.nsf-files.com/index.asp) (Notes Storage Format) v Lotus Notes:  
`bookmarks.nsf` ... naplánované úkoly v kalendáři  
`desktop8.ndf` ... Workspace – odkazy na databáze  
`as_NAME.nsf` ... Autosave  
`busytime.nsf` ... prázdné  
`headline.nsf` ... Subscriptions, odkaz na poštu  
`localfeedcontent.nsf` ... RSS kanály?  
`log.nsf` ... aktivita Lotus Notes  
`names.nsf` ... db všech jmen, se kterými se Lotus Notes setkal  
`perweb.nsf` ... asi bookmarky, historie atd. Lotus Notes Browseru  
`Cache.NDK` ... automaticky se vytvoří po startu Notes – všechna dříve načtená data  
`desktop8.ndk` ... prázdné, asi nějaké záložky pro Notes 8  
`diagindex.dbf` ... odkaz na složku s daty pro technickou podporu (v případě pádu Notes 8)  
`exec.dbf` ... odkaz na instalační složku Notes 8  
`help.dir` ... odkaz na složku s helpem  
`mail.box` ... odchozí složka mailu  
Ostatní důležité soubory:
`workspace/.metadata/*` ... posledně otevřená okna  
`workspace/.config/org.eclipse.update` ... soubor s licencí při startu  
`workspace/.config/rcpinstall.properties` ... soubor s licencí při startu  

### Programování agentů

Používá se Visual Basic. Create -> Agent, nebo View -> Agents  
`Dim Counter As Integer` ... (Dimension) definuje proměnnou Counter jako celočíselnou proměnnou  

```text
Dim s As New NotesSession
Dim ndb As NotesDatabase
Dim uiws As New NotesUIWorkspace
Dim doc As NotesDocument
Dim v As NotesView
```

`Messagebox "Canceled"` ... vyskočí hláška s nápisem "Canceled"  
`Dim uiws As New NotesUIWorkspace`
 ... NotesUIWorkspace – objekt aktuálního pohledu v Lotus Notes  
`` serv=uiws.Prompt(PROMPT_OKCANCELEDIT, "Server", "Type a name of the server, where the destination database is. If you want to copy documents into local server type explicit ""local"".", "local") ``
... načte do proměnné serv, co zadá uživatel do okynka. 1. parametr – definice tlačítek, 2. parametr – titulek okna, 3. parametr – co se uživateli zobrazí, 4. parametr – výchozí volba  
Příklad:

```basic
Sub Initialize
  Dim s As New NotesSession
  Dim db As NotesDatabase
  Dim ndb As NotesDatabase
  Dim uiws As New NotesUIWorkspace
  Dim doc As NotesDocument
  Dim ndoc As NotesDocument
  Dim v As NotesView

  Set db=s.CurrentDatabase

  serv=uiws.Prompt(PROMPT_OKCANCELEDIT, "Server", "Type a name of the server, where the destination database is. If you want to copy documents into local server type explicit ""local"".", "local")
  If serv="" Then
    Messagebox "Canceled"
    Exit Sub
  End If
  dbPath=uiws.Prompt(PROMPT_OKCANCELEDIT, "Database file", "Type a path to the database, where you want to store the documents. ", "archive/ibm02wrd.nsf")
  If dbPath="" Then
    Messagebox "Canceled"
    Exit Sub
  End If
  If serv="local" Then serv=""
  Set ndb=s.GetDatabase(serv, dbPath, False)
  If ndb Is Nothing Then
    Messagebox "Wrong database server or file path."
    Exit Sub
  End If
  
  Set v=db.GetView("AllButPerson")
  
  Set doc=v.GetFirstDocument
  Do While Not doc Is Nothing
    Set ndoc=doc.CopyToDatabase(ndb)
    Call ndoc.Save(True, False)
    Set doc=v.GetNextDocument(doc)
  Loop
End Sub
```

Views:  
Create -> View, nebo Actions -> View Options -> Design
