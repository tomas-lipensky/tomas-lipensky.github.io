---
title: chef
---

## Chef

Configuration management nástroj. Jednotlivé konfigurační kroky jsou nazývány recepty. Sady receptů jsou kuchařky.  
Chef může fungovat jako server/klient - klient ukládá konfiguraci prostředí do serverové databáze, recepty pak mohou tato data používat. Druhý režim práce se "Chef-solo".
Objekty:  
- Repozitář - obsahuje kuchařky
- kuchařky - obsahují recepty, atributy (default.rb), definice (/definitions), soubory (/files), knihovny (/libraries), metadata (metadata.rb), [vestavěné](https://docs.chef.io/resources.html) a [vlastní](https://docs.chef.io/lwrp.html) resources (mají různé typy - package, template, service) a vzory (/templates), testy. Kuchařky mohou mít verze
- recept - postupy
- (template) vzor - statická reprezentace souboru pro knihovny
- runlist - uspořádaný seznam receptů vybraných pro klienta
- environment - prostředí - prod, preprod, test
- politiky - role (web server, db), environment (prod), data bags (hesla atd), kuchařky (verzované)
- role - obsahují 0 a více atributů a runlistu. Každý node může mít 0 a více rolí

## Odkazy

[Chef kuchařky a recepty](chef-recipes) ... popis programování Chef cookbook a recipe  
[www.chef.io](https://www.chef.io/) ... domovská stránka  
[learn.chef.io](https://learn.chef.io/) ... tutorial Chefu  

## Komponenty

[Chef Development Kit](https://downloads.chef.io/chef-dk/)  
[Chef Supermarket](https://supermarket.chef.io/cookbooks) ... webový repozitář volných kuchařek (cookbooks). Nástroje:
1. [Berkshelf](https://docs.chef.io/supermarket.html) - závislosti mezi supermakety  
2. [Stove](https://github.com/sethvargo/stove) - nástroj na balení a publikování chef kuchařek
[Privátní supermarket](https://github.com/chef/supermarket), [Supermarket na omnibuse](https://github.com/chef/omnibus-supermarket) - kitchen-based prostředí pro omnibus balíčky  

Chef Analytics ... platforma na analýzu historických akcí a běhu a notifikací  
Chef Server ... má na starosti uložení receptů/kuchařek/konfigurací - tzv. chef-repo, obsahuje GUI  
Chef Client ... spravovaný node - klient co se umí připojit k serveru a stáhnout recepty a vykonat je, předat statistiky pro server  
WorkStation ... vývojová stanice obvykle s Development Kitem na vytváření a testování kuchařek  

Chef Vault ... bezpečnostní vrstva na správu data bags - json hodnot, obsahující třeba kredence  
[Kitchen](http://kitchen.ci/) ... prostředí pro testování receptů/kuchařek - součást DK  
ChefSpec ... testovací nástroj na testování resources a receptů - rozšíření RSpec (součást DK)  
Foodcritic ... testovací nástroj (součást DK)  
Chef Automate ... nabízí nástroj pro spojité dodávání infrastruktury i aplikací, používá InSpec a Habitat  
InSpec ... testing framework for infrastructure - compliance and security rules  
Habitat ... zabalení aplikace a automatizace do jednoho celku  
Ohai ... nástroj na detekci atributů nodu a poskytují jich klientovi, součást instalace klienta i DK  
`chef-zero` ... nástroj na provádění receptů bez Chef serveru.  

## Chef server

`chef-server-ctl status` ... status služeb  
chef-server-ctl reconfigure  
`chef-server-ctl org-list` ... seznam organizací  
`chef-server-ctl user-list` ... seznam uživatelů  
`chef-server-ctl org-user-add ORG USER` ... přidá uživatele USER do organizace ORG  
`chef-server-ctl tail` ... seznam log souborů a posledních záznamů  
[chef-server-ctl](https://docs.chef.io/server_users.html) user-create TLIP Tomas Lipensky tlip@email.ad 'heslo' ... vytvoří nového uživatele  
`/var/opt/opscode/nginx/ca/chef-server.crt` ... veřejný certifikát k https Chef serveru, použije se v klientech v trusted_certs  
`/etc/chef-server/*pem` ... klíče  
`chef generate repo my_chef_repo my_chef_repo; cd my_chef_repo` ... vytvoří repozitář  
`chef generate cookbook cookbooks/cookbook_httpd` ... vytvoří cookbook  
`chef generate template cookbooks/cookbook_httpd index.html` ... vytvoří template - index.html.erb  
`chef generate recipe cookbooks/cookbook_httpd index_page` ... vytvoří recept v kuchařce  
`knife exec -E 'api.delete("/association_requests/0a42df32f017ea88e4465168a755a4e1")' -s 'https://localhost/organizations/spolek' -u pivotal -k /etc/opscode/pivotal.pem` ... odebere pozvánku do organizace  
`knife raw /groups -s 'https://localhost/organizations/spolek' -u pivotal -k /etc/opscode/pivotal.pem` ... Seznam skupin v organizaci  
`knife raw https://mpllnx0189.mpl.michelin.com:443/organizations/michelin/search/node?q=*:*` ... API příkaz search - výstup JSON  
`knife exec -E "search(:node,'*:*').select{|n|n.run_list.empty?}.each{|n| puts n.name}"` ... Jiný způsob hledání, konkrétně nody s prázdným runlistem, výstup JSON  

## Chef workstation

`chef-apply hello.rb` ... aplikuje Ruby recept  
`knife configure` ... zkonfiguruje workstation  
`/etc/chef/*.pem, ~/.chef, c:\chef` ... klíč pro workstation  
`knife ssl fetch -s https://chefserver:443` ... získá klíč ze serveru a přidá to do trusted store - věří serveru  
`knife ssl check -s https://chefserver:443` ... otestuje klíč pro node  
$HOME/.chef/[knife.rb](https://docs.chef.io/config_rb_knife.html) ... konfigurační soubor klienta (knife)  
`knife client list` ... z workstation vylistuje nody  
`knife client show CLIENT` ... ukáže informace o klientovi  
`knife user list` ... z workstation ukáže uživatele  
[knife node](https://docs.chef.io/knife_node.html) list ... seznam nodů  
[knife bootstrap windows winrm 1.2.3.4 -A administrator -P heslo](https://developer.rackspace.com/blog/step-by-step-walkthrough-to-using-chef-to-bootstrap-windows-nodes-on-the-rackspace-cloud/) ... vzdálený bootstrap windows klienta (pěkný popis na Rackspace)  
knife [search](https://docs.chef.io/knife_search.html) node "tags:*ubuntu* OR roles:*ubuntu* OR NOT fqdn:*ubuntu* (etc.)" -a chef_environment ... hledání, výstup v txt, filtr na hodnoty (ukáže jen chef_environment)  
`knife search "platform:ubuntu* AND chef_environment:*_T_*" -a chef_environment` ... AND podmínka  
[knife exec -E "nodes.find("role:web_server") {|n| n.run_list.remove("role[web_server]"); }"](https://gist.github.com/ipedrazas/aadbaeb808f5ace5d3ce) ... odebere role web_server všem nodům s rolí web_server  
`knife exec -E "nodes.transform("chef_environment:_default") { |n| n.chef_environment("production-VM") }"` ... změna chef environmentu  
`knife exec -E "nodes.transform("NOT platform:win*") {|n| puts n.run_list << "role[linux]"; n.save }"` ... přidá role do runlistu

### Rozšíření

Pomocí Chef DK lze rozšiřovat knife o další moduly, např.:

[chef gem install knife-acl](https://github.com/chef/knife-acl) ... nainstaluje nový gem knife-acl  
[knife acl](http://www.rubydoc.info/gems/knife-acl/0.0.12) add group clients nodes cheftest1 update ... přidá skupině clients k nodu cheftest1 právo update  

## Chef klient

Chef klient je speciální uživatel, který reprezentuje identitu (osobu) počítače, která se připojuje
Chef nodu na Chef server. Chef node je reprezentace mašiny. Vytvoření spravované mašiny se skládá
z registrace node a klienta na Chef serveru, instalaci Chef klient programu na vzdálené mašině a
nastavení C:\chef nebo /etc/chef, nebo ~/.chef profilu pro chef-client ([client.rb](https://docs.chef.io/release/11-18/config_rb_client.html)). To vše se dá udělat
vzdáleně z Chef workstation pomocí příkazu "chef bootstrap", kde se pomocí ssh, či winrm připojí chef k
serveru, stáhne instalačku, nainstaluje, nakonfiguruje profil včetně klíčů, zaregistruje node a klienta
v chef serveru.

### Instalace

[knife bootstrap](https://docs.chef.io/install_bootstrap.html) windows winrm 95.138.188.93 -x Administrator -P A7not3si5ELo ... provede vše z workstation co je popsáno níže  
[knife client](https://docs.chef.io/knife_client.html) create cheftest1 ... vytvoří novou identitu cheftest1 na chef serveru, vytvoří klíč  
`knife node create cheftest1` ... vytvoří nový objekt node cheftest1 na chef serveru  
`rpm -i chef-12.9.41-1.el6.x86_64.rpm` ... instalace klienta  
`mkdir /etc/chef` ... vytvoří adresář pro konfiguraci  
`cp chef-validator.pem /etc/chef/validation.pem` ... zkopíruje validation privátní klíč nutný k registraci klienta/node  
`knife ssl fetch -s https://chefserver:443` ... získá veřejný klíč chef serveru a přidá jej do klíčenky důvěryhodných serverů pro knife příkaz  
`cp -r $HOME/.chef/trusted_certs /etc/chef/` ... prekopíruje klíčenku do konfiguračního adresáře klienta

```ruby
echo '
log_level        :info
log_location     STDOUT

chef_server_url  "https://chefsrv.ico25.com/organizations/tlorg"
validation_client_name "tlorg-validator"
client_key       "c:/chef/test_node.pem"
validation_key   "c:/chef/validation.pem"

file_cache_path  "c:/chef/cache"
file_backup_path "c:/chef/backup"

node_name        "test_node"

trusted_certs_dir "c:/chef/trusted_certs"' > c:/chef/client.rb
```

`knife ssl check -c C:\chef\client.rb` ... ověří SSL certifikaci vedoucí [client.rb](https://docs.chef.io/release/11-18/config_rb_client.html) (klientské konfiguraci)  
`chef-client` ... klient se připojí k Chef serveru a pokusí se vykonat runbook ([možné problémy](https://docs.chef.io/errors.html#forbidden)  

`chef-client` ... registruje node na serveru, používá konfiguraci z konfiguračního souboru client.rb  
`chef-client -S https://chefserver:443 -K /etc/chef/chef-validator.pem` ... chef-client přijímá i argumenty v příkazové řádce  
`/etc/chef/*.pem, ~/.chef, c:\chef` ... klíče pro klienta  

## Databag

Skladiště dat pro jednotlivé nody atd., může obsahovat důvěrná data jako hesla, proměnné atd.

`knife vault delete sea power` ... smaže databag  

## Chef cookbook

knife cookbook create motd  
vi $COOKBOOKS/motd/recipes/a.rb  
knife cookbook test motd  
knife cookbook upload motd  
knife cookbook list  
knife node run_list add tluatwb1 motd  
`chef-client` ... aplikuje recept na klientovi  
`chef-client --local-mode hello.rb` ... aplikuje recept na lokálním stroji  
`chef-client --local-mode --runlist 'recipe[cookbook_httpd::default]'` ... aplikuje runbook, který obsahuje jen jeden recept "default" z kuchařky "cookbook_httpd"  
`chef-client -z -o helloworld` ... aplikuje cookbook helloworld (~/cookbooks/helloworld/recipes/default.rb)  

### Supermarket

`chef gem install knife-supermarket` ... nainstaluje knife supermarket na Workstation aby se dalo pracovat se Supermarketem  
chef install knife-supermarket  
[supermarket-ctl reconfigure](https://github.com/chef/omnibus-supermarket/tree/master/cookbooks/omnibus-supermarket) ... nástroj na provádění omnibus balíčků  
[supermarket-ctl](https://docs.chef.io/ctl_supermarket.html) ... příkaz na ovládání Supermarketu - start, stop služeb, konfigurace atd  
[knife.rb](https://docs.chef.io/config_rb_knife.html) ... přidej "knife[:supermarket_site] = 'https://your-private-supermarket'" odkaz na vlastní supermarket  
`knife ssl fetch https://default-centos-66` ... získá ssl údaje  
`knife ssl check https://default-centos-66` ... ověří je  
`knife supermarket share mycookbook "Other"` ... uploadne kuchařku na Supermarket  
[knife supermarket](https://docs.chef.io/plugin_knife_supermarket.html) ... interaktování se supermarketem, download, search, install, list nepotřebuje účet  
[supermarket.rb](https://docs.chef.io/config_rb_supermarket.html) ... parametry supermarketu  
`supermarket-ctl reconfigure` ... rekonfigurace Supermarketu po změně údajů  
[RESTful API](https://supermarket.chef.io/api/v1/cookbooks)  
Popis API ... [https://docs.chef.io/api_cookbooks_site.html](https://docs.chef.io/api_cookbooks_site.html)  
fieri ... dodatečná služba Supermarketu na testování verze kuchařek, musí se povolit  

### role

[Pěkný tutorial](http://mycodingtales.com/posts/automation-with-chef-part-4-setting-up-chef-client/) na vytvoření role  
`knife role list` ... seznam rolí  

### Kitchen

definice v .kitchen.yml  
Umožňuje testování kuchařky v mnoha cloudech a virtualizacích  
Nabízí image z [Bento](https://github.com/chef/bento)  

## [Cena](https://www.chef.io/pricing/), licence

Chef Basics - zdarma  
[Hosted Chef](https://manage.chef.io/signup) - do 5 zdarma, více jak 5 72$ za rok/instance  
[Chef Automate](https://www.chef.io/automate/) - $137/instance/rok - obsahuje Chef Manage (Web Management portal) a jiné  

## Chef recepty

### Proměnné

[node['platform'](https://docs.chef.io/attributes.html)] ... Operační systém node, např. 'windows'  
`node['platform_version'], node['ipaddress'], node['macaddress'],` ... další proměnné  
[node.default['apache']['dir'](https://docs.chef.io/attributes.html)] ... proměnná z konfiguračního souboru (cookbook/attributes)  
`node.chef_environment` ... prostředí  
node.name

## Třídy

this_node=[Chef::Node](http://www.rubydoc.info/github/opscode/chef/Chef/Node).load(node.name) ... vytvoří objekt, do kterého se načte Chef objekt - node  
`this_node.run_list << "role[windows100]"` ... nastaví run list  

## resources

[Vytváření vlastních LWRP resources](https://docs.chef.io/custom_resources.html)  
[Vytváření LWRP resources](http://dougireton.com/blog/2012/12/31/creating-an-lwrp/)

```ruby
file '/etc/motd' do
      content 'Welcome to Chef'
end
```

```ruby
file '/tmp/motd' do
  action :delete
end
```

```ruby
package 'httpd'

service 'httpd' do
  action [:enable, :start]
end

template '/var/www/html/index.html' do
  source 'index.html.erb'
end
```
