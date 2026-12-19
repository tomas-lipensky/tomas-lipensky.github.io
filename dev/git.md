---
title: GIT
---

## Externí odkazy

[A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/)  
[Best practice](https://www.git-tower.com/learn/git/ebook/en/command-line/appendix/best-practices)  
[Tutorial on workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/centralized-workflow)  

## Užitečné nástroje

[pre-commit](https://pre-commit.com) ... automatické akce v případě volání git hooku, jako třeba git commit. Např automaticky zformátuje a zvaliduje kód  
conventional commits ... prefix konvence commitů pro lepší rozpoznání účelu a pro automatické generování changelogu  
[auth-changelog](https://github.com/cookpete/auto-changelog) ... automatické generování changelogů  
[článek](https://medium.com/opensight-ch/git-semantic-versioning-and-conventional-commits-564aece418a0) o použití sematického verzování, conventional commits, release note, change logu atd  
[Submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules) ... možnost mít v git repozitáři namountované i jiné repozitáře v podadresářích, když máme závislosti na jiné repozitáře  

## git proměnné

`git config --global user.name "John Doe"`  
`git config --global user.email johndoe@example.com`  
`git config --list` ... seznam proměnných  
`git config --list --system` ... zobrazí systémové proměnné  
`git config --list --global` ... zobrazí globální proměnné  
`git config --list --show-origin` ... zobrazí všechny proměnné a kde jsou definovány  
`git config --global alias.co checkout` ... aliasy  
`git config --global credential.helper cache` ... cacované kredence  
/etc/gitconfig ... system config  
~/.gitconfig, ~/.config/git/config ... global config  
.git/config ... local config  
`git help` ... help  
`git help remote` ... help k remote  

## Vytvoření repozitáře, práce s repozitáři

`git init` ... vytvoření lokálního repozitáře v aktuálním adresáři  
`git clone git@github.rtp.raleigh.ibm.com:tomas.lipensky-cz/bi-dwh_tools.git` ... vytvoří adresář bi_dwh_tools s klonem repozitáře z URL  
`git remote -v` ... vypíše repozitáře a jejich adresy v daném git adresáři  
`git remote` ... ukáže aktuální vzdálený repozitář  
`git remote add repo2 URL` ... přidá nový vzdálený repozitář (git server)  
`git fetch repo2` ... získání všech změn ve všech větvích z git serveru repo2, co nejsou v lokálním repu, nepřepíše lokální soubory  
`git pull vetev1` ... fetch z git serveru a aplikování změn (merge) na větev vetev1  
`git pull` ... fetch a merge  
`git push origin master` ... publikuje změny větve master na git server origin  
`git push origin test:master` ... publikuje lokální větev test do vzdálené master  
`git push` ... publikuje změny všech větví na aktuální git server  
`git remote show repo2` ... ukáže stav na serveru repo2  
`git remote rename origin repo2` ... přejmenuje git server origin na repo2  

### Práce s kódem, schvalování změn, historie

`git status` ... aktuální větev a změny v ni  
`git status -s` ... aktuální změny - 1 soubor = 1 řádek  
`git add service_scanner.sh *.txt` ... přidání souboru do stage - kontrola GITem, po commitu se to uloží k dané verzi projektu  
`git blame -L 5,10 helm/values.yaml` ... ukáže autory jednotlivých řádků  
`git commit -m "komentář k commitnutí"` ... potvrzení kódu k odeslání u všech souborů přidaných pomocí add  
`git commit --amend` ... oprava posledního commitu  
`git commit --fixup 1e30877` ... commitne změny jako opravu commitu 1e30877  
`git reset HEAD service_scanner.sh` ... odebere soubor service_scanner z commitu  
`git reset --hard origin/dev` ... přepíše na tvrdo lokální změny  
`git checkout -- service_scanner.sh` ... vrátí změny z service_scanner.sh, které jsme provedli v souboru  
[git log](https://git-scm.com/book/en/v2/Git-Basics-Viewing-the-Commit-History) ... seznam historie commitů - check sum, popis, datum, autor  
`git log --pretty=oneline` ... jednořádkový, pouze check sum a popis  
`git log -p` ... ukáže historii i se změnami  
`git log --stat` ... ukáže jen statistiky změn  
`git log --oneline -5 --author lipensky --before "Fri Mar 26 2009"` ... filtr pro log  
`git log --diff-filter=D --summary --all --` ... ukáže historii commitů včetně commitnutých souborů  
`git show` ... ukáže poslední změny  
`git diff` ... porovná změněný soubor oproti původnímu (z git lokálních repozitáře)  
.gitignore ... ignore list pro stage a commit  
`git rm a.txt` ... odebere z repozitáře a.txt  
`git mv b.txt a.txt` ... přejmenuje v repozitáři b.txt na a.txt  

`git reflog` ... seznam změn  
`git revert` ... vrátí změny  
`git reset` ... pozor, může být nebezpečné, ztráta změn  
`git rebase -i --autosquash 7dbe2a9` ... rebase - sloučí fixupy (opravy), otevře v rebase interaktivním módu  
`git merge origin master` ... udělá pull commitů z masteru a jejich merge do aktuální větve  
`git rebase -i HEAD~3` ... rebase posledních 3 commitů  
`git shortlogs` ... vylistuje commity podle autora  
`git gc` ... garbage collection  

### Tagy

Více info: [https://git-scm.com/book/en/v1/Git-Basics-Tagging](https://git-scm.com/book/en/v1/Git-Basics-Tagging)

`git tag -a 1.0.1 -m "applied hotfix 1"` ... přidá tag k poslední změně (commitu)  
`git tag -a 1.0.0 -m "initial version" 20721acbb115cc33848dfcc21` ... otaguje commit, jehož check sum, nebo jeho část je v parametru  
`git show 1.0.1` ... ukáže změny pro daný tag  
`git tag` ... seznam tagů  
`git push origin --delete TAG` ... smaže na vzdáleném repozitáři tag TAG  
`git push -d origin release/1.2.3` ... smaže vzdálenou větev release/1.2.3  
`git tag pracovni` ... přidá lehký tag - bez komentáru, k poslednímu commitu  
`git tag -l "prac*"` ... vylistuje všechny tagy, co začínají na prac  
`git push REMOTE TAG` ... odešle změny do repozitáře REMOTE s tagem TAG, jinak se tagy nepřenášejí  
`git push REMOTE --tags` ... odešle změny do repozitáře, přenese i tagy  
`git notes add -m "Zkontrolováno 2019/05/12"` ... přidání note  

### Větve / branches

Více o větvích: [https://git-scm.com/book/en/v1/Git-Branching-Basic-Branching-and-Merging](https://git-scm.com/book/en/v1/Git-Branching-Basic-Branching-and-Merging)

`git checkout master` ... přepne HEAD - ukazatel na aktuální větev na "master" a přehodí všechny soubory na aktuální soubory z větve master  
`git checkout -b hotfix1` ... vytvoří z aktuální větve novou větev hotfix1 a přepne se do ni  
`git commit -a -d "oprava hotfix1"` ... add (-a = add na všechny soubory, co se změnily) a commit (schválení změn)  
`git checkout master` ... přepne zpět do původní větve  
`git branch -d hotfix1` ... smaže větev hotfix1  
`git push -d origin release/1.2.3` ... smaže vzdálenou větev release/1.2.3  
`git branch` ... seznam větví, ukáže aktuální  
`git checkout -b hotfix1 origin/hotfix1` ... vytvoří novou lokální větev - kopii vzdálené větve hotfig1  
`git rebase master` ... jako merge, ale není fast forward, feature branch A-B-C-D, master branch A-B-E-F, výsledek A-B-E-F-C-D
`git merge master` ... sjednotí změny - přijme změny z master do aktuální branche, feature branch A-B-C-D, master branch A-B-E-F, výsledek A-B-C-D-E-F  

### git vnitřnosti

`git count-objects -v` ... statistiky objektů  

### git flow

Po doinstalovani doplnku [flow](http://danielkummer.github.io/git-flow-cheatsheet/)
lze ridit vyvoj (management vice vetvi) jednodusseji.

### Vyřešení konfliktu

`git checkout master`  
`git branch nova-vetev-na-ulozeni-konfliktnich-commitu`  
`git fetch --all`  
`git reset --hard origin/master`  

### GitLab

[GitLab api - skupiny](https://docs.gitlab.com/ce/api/groups.html)  
[GitLab api - projekty](https://docs.gitlab.com/ee/api/projects.html)  
`curl -k --header "PRIVATE-TOKEN: $TOKEN" https://gitlab.url.com/api/v3/groups/my-group 2>/dev/null | grep -o "[^,\"]\+:my-group/[^,\"]\+\.git"` ... url na vylistování objektů skupiny  

### Scenare

#### Očištění .git adresáře

Zdroj: <https://stackoverflow.com/questions/5613345/how-to-shrink-the-git-folder>:  

```bash
git clone remote-url
for branch in `git branch -a | grep remotes | grep -v HEAD | grep -v master`; do
    git branch --track ${branch##*/} $branch
done

#!/bin/bash
#set -x

# Shows you the largest objects in your repo's pack file.
# Written for osx.
#
# @see http://stubbisms.wordpress.com/2009/07/10/git-script-to-show-largest-pack-objects-and-trim-your-waist-line/
# @author Antony Stubbs

# set the internal field separator to line break, so that we can iterate easily over the verify-pack output
IFS=$'\n';

# list all objects including their size, sort by size, take top 10
objects=`git verify-pack -v .git/objects/pack/pack-*.idx | grep -v chain | sort -k3nr | head`

echo "All sizes are in kB. The pack column is the size of the object, compressed, inside the pack file."

output="size,pack,SHA,location"
for y in $objects
do
    # extract the size in bytes
    size=$[^1]

[^1]: `echo $y | cut -f 5 -d ' '`/1024
    # extract the compressed size in bytes
    compressedSize=$[^2]

[^2]: `echo $y | cut -f 6 -d ' '`/1024
    # extract the SHA
    sha=`echo $y | cut -f 1 -d ' '`
    # find the objects location in the repository tree
    other=`git rev-list --all --objects | grep $sha`
    #lineBreak=`echo -e "\n"`
    output="${output}\n${size},${compressedSize},${other}"
done

echo -e $output | column -t -s ', '

git filter-branch --tag-name-filter cat --index-filter 'git rm -r --cached --ignore-unmatch filename' --prune-empty -f -- --all

rm -rf .git/refs/original/

git reflog expire --expire=now --all

git gc --prune=now

git gc --aggressive --prune=now
git push origin --force --all
git push origin --force --tags
```

#### Migrace repozitáře

```bash
git clone --mirror REPO
git lfs install --local
git lfs migrate import --verbose --above=100MB --everything
git remote add github REPO2
git lfs fetch --all
git push github --mirror
git lfs push github --all
```
