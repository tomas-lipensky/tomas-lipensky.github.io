---
title: OpenStack
---

## Odkazy

[Popis YAMLu](http://docs.ansible.com/ansible/YAMLSyntax.html) - YAML Ain't Markup Language - na Ansible stránkách  
[Heat Orchestration Template](http://docs.ansible.com/ansible/YAMLSyntax.html) - [YAML](http://yaml.org/) soubor na popsání Heat obrazu  
[Úvod do tvoření Heat obrazu](https://support.rackspace.com/how-to/building-cloud-orchestration-templates/), [Heat obrazy 1](https://developer.rackspace.com/blog/openstack-orchestration-in-depth-part-1-introduction-to-heat/) a [Heat obrazy 2](https://developer.rackspace.com/blog/openstack-orchestration-in-depth-part-2-single-instance-deployments/) na Rackspace  
[OpenStack Orchestration In Depth, Part I: Introduction to Heat](https://developer.rackspace.com/blog/openstack-orchestration-in-depth-part-1-introduction-to-heat/)  
[OpenStack Orchestration In Depth, Part II: Single Instance Deployments](https://developer.rackspace.com/blog/openstack-orchestration-in-depth-part-2-single-instance-deployments/)  
Sebastien Han's blogs: [Delete VM in error state](https://www.sebastien-han.fr/blog/2012/07/10/delete-a-vm-in-an-error-state/), [where does my instance run](https://www.sebastien-han.fr/blog/2012/12/20/where-does-my-instance-run/), [rsyslog](https://www.sebastien-han.fr/blog/2012/12/05/openstack-and-rsyslog/)  

## Start/Stop/Status

[Managing IBM Cloud Orchestrator services manually](https://www.ibm.com/support/knowledgecenter/SS4KMC_2.4.0/com.ibm.sco.doc_2.4/c_managing_ico_services_manually.html)  
`/opt/ibm/ccs/scui/scoStart.sh` ... spustí Self-service user interface  
`ps -ef | grep scui` ... ukáže běžící procesy Self-service user interface  
`/opt/ibm/pcg/startServer.sh` ... spustí Public Cloud Gateway  
`ps -ef | grep pcg` ... ukáže běžící procesy Public Cloud Gateway  
`nova-manage --version` ... verze OpenStacku  

## OpenStack komponenty

Nova ... správa virtuálních strojů  
Cinder ... blokové zařízení - disky  
Swift ... (sklad objektů) sbírá a uchovává nestrukturovaná data pomocí HTTP  
Neutron ... síťová komponenta  
Keystone ... Služba identit uživatelů OpenStacku  
Glance ... Správce diskových obrazů  
Ceilometer ... monitoruje a účtuje za služby  
Horizon ... webový portál na práci s OpenStack službami  
Heat ... API na management služeb  
Trove ... poskytování databází  

## Služby

`cinder service-list` ... seznam Cinder služeb  
`nova-manage service list` ... seznam Nova služeb  

## OpenStack logy

`/var/log/nova/scheduler.log`  
`/var/log/powervc/nova-powervc.log`  

## OpenStack příkazy

`source /root/openrc`  
`nova list` ... seznam serverů a jejich status  
`nova show IP` ... informace o serveru  
`nova service-list`  
`service openstack-nova-compute restart`  
`nova-manage service list` ... seznam služeb a jejich status, včetně availability zón  
`nova-manage host list` ... seznam hostovacích služeb (ESX serverů)  
`nova --os-region-name REGION availability-zone-list` ... vylistování availability-zón v jiném regionu  
`openstack extension list -c Alias -c Name --network` ... seznam rozšíření  

## OpenStack HA

`nova host-update compute-01 --maintenance enable` ... přepne jeden node HA OpenStacku do maintenance módu  
`nova-manage service disable --host=NODE1 --service=SERVICE1` ... vypne službu SERVICE1 na daném node NODE1 OpenStacku  

## Availability zone, agregace, hostovací stroje

**Agregace (host agregate)** - je seskupování hostů s asociovanými metadaty. Host může být přiřazen do více agregací. Agregace mohou tvořit availability zónu.
[Pěkný článek na RedHat dokumentaci](https://access.redhat.com/documentation/en-us/red_hat_openstack_platform/8/html-single/architecture_guide/)  

`nova aggregate-list` ... seznam agregací a availability zón  
`nova aggregate-create test-aggregate blabla` ... vytvoří agregaci test-aggregate v availability zone blabla  
`nova aggregate-set-metadata 1 coolhardware=true` ... přidá metadata do agregace  
`nova host-list` ... seznam hostů a availability zón  
`nova aggregate-add-host 3 openstack` ... propojí agregaci s hostem  
`nova aggregate-details test-aggregate` ... informace o agregaci  
`openstack availability zone list` ... seznam availability zón  
`nova availability-zone-list` ... seznam služeb a jejich status, včetně availability zón  
`nova host-describe CLUSTER1` ... popíše host CLUSTER1  
`nova hypervisor-servers CLUSTER1` ... seznam instancí, které jedou na hostu (a asociovaném hypervizoru)  

### Virtuální stroje - Stacky (Nova)

`heat stack-list`  
`heat stack-show STACKNAME`  
`heat resource-list STACKNAME` ... ukáže nova instancí a ostatní zdroje použité při sestavování Stacku  
`openstack stack create --template server_console.yaml --parameter "image=cirros" MYSTACK` ... vytvoří stack z YAML souboru  
`nova service-list`  
`nova list` ... seznam virtuálních strojů  
`openstack server list` = `nova list`  
`nova-manage vm list` ... seznam VM
`nova show ee602ea2-59de-4c57-a242-db86e345a78f | grep tenant_id | awk '{ print $4 }'` ... ukáže ID PROJEKTU, kde se nachází VM  
`db2 connect to NOVA; db2 -x "select HOST from NOVA.INSTANCES where UUID = '503d0a17-7e54-704e-8e5e-8e68d596a8aa' "|sed -e 's/  *$//g'` ... napíše k instanci UUID host na vCentru  

### Hypervizory - Clustery ESX hostovacích strojů

`nova hypervisor-list` ... seznam clusterů ESX hostovacích strojů  
`nova hypervisor-show 1` ... ukáže hypervizor  
`nova hypervisor-servers CLUSTER2` ... seznam hostovaných serverů na hypervizoru CLUSTER2  
`sudo nova-manage vm list | column -t` ... seznam všech VM a hypervizorů (i smazaných, které byly a jsou hostovány)  
`cat /var/lib/nova/instances/compute_nodes` ... seznam hypervizorů - compute nodů  

### Obrazy - images

[`openstack image`](http://docs.openstack.org/user-guide/common/cli-manage-images.html) `list`  
`openstack image show RHEL6.6-ICO2.5`  
`/etc/glance/glance-api.conf` ... konfigurační soubor  
`openstack image set --property short-id=fedora23 name-of-my-fedora-image` ... nastaví krátký název pro dlouhý název  
`/var/log/nova/discovery.log` ... objevení nových změn v obrazech  
`glance image-list` ... seznam obrazů  
`glance image-delete 91c7a986-002f-46d2-bc20-99a2c7ef2e2` ... smaže obraz v ICO  
`service nova-discovery restart` ... restartuje službu nova-discovery  

### Volumes - disky

`/etc/cinder/`[`cinder.conf`](https://docs.openstack.org/kilo/config-reference/content/section_volume-misc.html) ... konfigurační soubor  
`openstack volume create --image 8bf4dc2a-bf78-4dd1-aefa-f3347cf638c8 --size 8 --availability-zone nova my-new-volume`  
`cinder create --availability-zone nova --storage-type GOLD --display-name TL-disk1 10` ... vytvoří 10GB disk TL-disk1 v availability zone (jiné, než v Nove, [definuje se v cinder.conf](https://ask.openstack.org/en/question/28019/how-to-create-new-availability-zone-in-cinder-there-is-no-info-in-mans/)) a storage type GOLD  
`openstack volume list`  
`openstack volume create --image 376bd633-c9c9-4c5d-a588-342f4f66d086 --size 1 --availability-zone nova test` ... vytvoří disk z obrazu  
`openstack server add volume 84c6e57d-a6b1-44b6-81eb-fcb36afd31b5 573e024d-5235-49ce-8332-be1576d323f8 --device /dev/vdb` ... připojí disk k instanci  
`openstack volume show 573e024d-5235-49ce-8332-be1576d323f8` ... ukáže info o disku  
`openstack server remove volume 84c6e57d-a6b1-44b6-81eb-fcb36afd31b5 573e024d-5235-49ce-8332-be1576d323f8` ... odebere disk z instance (VM)  
`openstack volume set 573e024d-5235-49ce-8332-be1576d323f8 --size 10` ... změní velikost disku  
`openstack volume delete my-new-volume` ... smaže disk (pokud nelze, musí se aplikovat [toto](https://ask.openstack.org/en/question/66918/how-to-delete-volume-with-available-status-and-attached-to/))  

### Síť

`openstack network list` ... seznam sítí  
`openstack network show VL123` ... popis sítě  
`neutron router-list`  
`neutron subnet-list`  
`neutron port-list`  
`neutron agent-list`  
`neutron port-list` ... seznam obsazených portů (IP adres)  
`neutron port-show portID` ... informace o obsazeném portu  
`neutron port-delete portID` ... smazání obsazeného portu (například pokud byl stroj smazán mimo OpenStack)  

### Flavory

[`openstack flavor`](http://docs.openstack.org/admin-guide/cli-manage-flavors.html) `list` ... seznam možných velikostí kontejnerů  
`openstack flavor create FLAVOR_NAME --id FLAVOR_ID --ram RAM_IN_MB --disk ROOT_DISK_IN_GB --vcpus NUMBER_OF_VCPUS` ... vytvoří nový kontejner  
`openstack help flavor create` ... nápověda  
`openstack flavor delete FLAVOR_ID` ... smazání kontejneru  

## Uživatelé, projekty, role

`openstack project list` ... seznam projektů  
`openstack project show admin` ... informace o projektu admin  
`openstack user list`  
`openstack role list`  
`openstack role assignment list --user USER_NAME --project PROJECT_ID --names`  
`openstack role add --user demo --project test-project new-role`  
`openstack role create new-role`  
`openstack user delete USER_NAME`  
`openstack user set USER_NAME --enable`  
`openstack user set USER_NAME --name user-new --email new-user@example.com`  
`openstack user create --project new-project --password PASSWORD new-user`  
`openstack project delete PROJECT_ID`  
`openstack project set PROJECT_ID --disable`  
`openstack project set PROJECT_ID --name project-new`  
`openstack project create --description 'my new project' new-project --domain default`  
`openstack security group list`  
`openstack security group rule list default`  
`openstack security group show default`  

## Ovladače

[VMware driver and OpenStack Kilo (version)](https://docs.openstack.org/kilo/config-reference/content/vmware.html)  
[VMware and VMDK support](https://docs.openstack.org/kilo/config-reference/content/vmware-vmdk-driver.html)  
[VMware - Storage Policy Based Management (SPBM) - Storage profily pro VM](https://specs.openstack.org/openstack/nova-specs/specs/kilo/implemented/vmware-spbm-support.html)  
[VMware - Cinder storage profile support](https://wiki.openstack.org/wiki/Cinder/VMwareVmdkDriver/vmdk-storage-policy-volume-type)  

## Podpůrné nástroje

[Cloudbase-init](http://wiki.cloudbase.it/cloudbaseinit-doc) ... bootstrap Windows  
[Cloud-init](https://raymii.org/s/tutorials/Automating_Openstack_with_Cloud_init_run_a_script_on_VMs_first_boot.html) ... bootstrap Linuxu a AIXu  
[Popis fází bootstrapu cloud-initu](http://cloudinit.readthedocs.io/en/latest/topics/boot.html) nebo totéž na [Archlinux wiki](https://wiki.archlinux.org/index.php/Cloud-init)  
[Userdata pro cloud-init](http://cloudinit.readthedocs.io/en/latest/topics/examples.html) nebo DigitalOcean nebo [na GitLabu](https://gist.github.com/arnaudmorinol/4d2c9ab52a97afd31f5b)  

## Databáze objektů

`db2 connect to NOVA`  
`db2 "select HOST from NOVA.INSTANCES where UUID = '$i' "`  

`db2 connect to cinder`  
`db2 'select * from CINDER."volumes" FETCH FIRST 2 ROWS ONLY'`
