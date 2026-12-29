---
title: tfs
---

## TFVC - Team Foundation Version Control

TFS - Team Foundation Server hostuje TFVC

## TEE - Team Explorer Everywhere

[https://github.com/microsoft/team-explorer-everywhere](https://github.com/microsoft/team-explorer-everywhere)  
Rider od JetBrains  

### TFS-CLI

[https://github.com/microsoft/tfs-cli](https://github.com/microsoft/tfs-cli)  
[https://docs.microsoft.com/en-us/azure/devops/repos/tfvc/use-team-foundation-version-control-commands?view=azure-devops](https://docs.microsoft.com/en-us/azure/devops/repos/tfvc/use-team-foundation-version-control-commands?view=azure-devops)  

#### Instalace

`sudo apt install default-jre openjdk-8-jre`  
`mkdir ~/bin`  
`update-alternatives --config java`  
`unzip Downloads/TEE-CLC-14.134.0.zip`  
``alias tf="`pwd`/TEE-CLC-14.134.0/tf"``  

`tf workspace -new ORGANIZACE -collection:https://ORGANIZACE.visualstudio.com` ... registrace organizace, autentifikace  
`tf workspaces` ... listování workspace  
`tf changeset 420564` ... informace o changesetu  
`tf dir -workspace:ORGANIZACE $/`  
`tf workfold -workspace:ORGANIZACE -map "$/PROJEKT" /project/PROJEKT` ... zmapování workspace s adresářem  
`cd /project/PROJEKT; tf workfold` ... ukáže informace o mappingu  
`tf dir /adresar/podadresar` ... vylistuje soubory/adresáře  
`tf get /adresar/podadresar` ... stáhne rekurzivně danou cestu  
`tf getcs -changeset:420564` ... informace o changesetu  
`tf info /adresar/podadresar` ... informace o souboru z TFVC (changeset, ...)  
`tf checkin soubor1 soubor2 -comment:'komentář'` ... checkin (commit) souborů  
`tf merge /recursive /version:C162489~C162489 "$/SourceBranch" "$/TargetBranch"` ... merge z jedné větve do druhé, použije changeset C162489, vyžaduje checkin(commit) k synchronizaci se serverem, je třeba být v rootu (adresář odkud jsou vidět větve; [dokumentace tf merge](https://docs.microsoft.com/en-us/previous-versions/visualstudio/visual-studio-2010/bd6dxhfy(v=vs.100)?redirectedfrom=MSDN))  

`tf checkin -comment:"added readme"` ... udělá commit (checkin), [dokumentace tf checkin](https://docs.microsoft.com/en-us/azure/devops/repos/tfvc/checkin-command?view=azure-devops)  

`tf resolve -auto:AutoMerge` ... když konflikty, vyřeší  
`tf resolve -auto:TakeTheirs` ... když konflikty, vyřeší, preferuje source branch  

### GIT-TFS

[https://github.com/git-tfs/git-tfs](https://github.com/git-tfs/git-tfs)
