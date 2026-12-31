---
title: ESX
---

## Externí odkazy

[virtuallyGhetto](https://www.virtuallyghetto.com/kickstart) ... výborné stránky o automatizaci VMware infrastruktury (William Lam)  
[vCenter](https://www.vmware.com/cz/products/vcenter-server.html)  
[vCenter Server Appliance](https://docs.vmware.com/en/VMware-vSphere/6.5/com.vmware.vsphere.vcsa.doc/GUID-223C2821-BD98-4C7A-936B-7DBE96291BA4.html) – vCenter na Linuxu – dedikovaný Linux + PostgreSQL + vCenter SA jako Linux alternativa k vCenteru  
[PowerCLI](https://www.powershellgallery.com/packages/VMware.PowerCLI/10.0.0.7895300) – rozšíření PowerShellu pro administraci vCentera (i pro [Linux](https://virtualizationreview.com/articles/2017/06/01/how-to-install-and-use-powershell-and-powercli-on-linux.aspx))  

## Start/stop/status/info

`vim-cmd vmsvc/getallvms` ... seznam virtuálních strojů (VM), jejich VMID  
`vim-cmd vmsvc/get.config 3` ... výpis konfigurace 3. VM  
`vim-cmd solo/registervm /vmfs/volumes/534d2847-a2/POCITAC1.vmx` ... registrace nové VM  
`vim-cmd vmsvc/power.on 5` ... start virtuální mašiny  

## Status/Info/Logy

`vmware -v` ... verze ESX  

### URL

`https://hostname:port/vsphere-client/` ... vCenter (port např. 9443)  
`https://hostname/` ... ESX  

### Disky, VMKF oddíly

`ls /vmfs/devices/disks/`  
`esxcfg-scsidevs -l | grep "Console Device:"` ... seznam použitých disků  
`esxcli system boot device get` ... vypíše bootovací disk  
`esxcli storage core path list` ... cesty ke storage  
`vmkfstools -P "/vmfs/volumes/DatastoreName"` ... informace, na kterém disku je daný volume  
`partedUtil get "/vmfs/devices/disks/mpx.vmhba0:C0:T0:L0"` ... informace o disku  
`partedUtil getptbl "/vmfs/devices/disks/DeviceName"` ... ukáže jednotlivé oddíly na disku  
`partedUtil resize "/vmfs/devices/disks/mpx.vmhba0:C0:T0:L0" 3 10229760 40000000` ... rozšíření  
`partedUtil fixGpt` ... oprava GPT  
`vmkfstools --growfs "/vmfs/devices/disks/device:partition" "/vmfs/devices/disks/device:partition"` ... rozšíření volume  
`fdisk -u /vmfs/devices/disks/mpx.vmhba0:C0:T0:L0` ... ukáže informace o partition  
`vmkfstools -V` ... refresh VMKF volumes  

## VMDK - diskové soubory

`esxcfg-module multiextent` ... načte modul pro spojování vícenásobných diskových souborů  
`vmkfstools -i BigDataSolutions_Base-cl5.vmdk BigDataSolutions_Base-cl5-all.vmdk -d thin` ... spojí vícesouborový diskový soubor  
`vmkfstools -i a.vmdk b.vmdk` ... naklonuje vmdk  
`vmkfstools -c 2048m testdisk.vmdk` ... vytvoří nový disk device  
`vmkfstools -X 6G testdisk.vmdk` ... rozšíří existující disk device  
`vmkfstools -i testdisk.vmdk testclone.vmdk -d thin` ... naklonuje disk (vytvoří kopii)  
`vmkfstools -U testdisk.vmdk` ... smaže existující disk  
`vmkfstools -E testclone.vmdk test.vmdk` ... přejmenuje disk  

### Snapshoty, ESXv5

`vim-cmd vmsvc/get.snapshotinfo 3` ... informace o snapshotu  
`vim-cmd vmsvc/snapshot.get 3` ... informace o snapshotu pro vmid=3  
`vim-cmd vmsvc/snapshot.create CH50079753 desc no` ... vytvoření snapshotu  
`vim-cmd vmsvc/power.getstate 3` ... zjistí, jestli je VM3 zapnuta  
`vim-cmd vmsvc/snapshot.removeall 10` ... smaže všechny snapshoty pro VM10  

## Snapshoty, ESXv4.1-

`vmware-cmd /vmfs/volumes/47ecbe04-acfca740-564c-001a4be960e0/VMname/VMname.vmx createsnapshot name desc 0 0`  

### Licence

`vim-cmd vimsvc/license --show`  
`vim-cmd vimsvc/license --set XXXXX-XXXXX-XXXXX-XXXXX-XXX11`  

### Síťové nastavení

`esxcli network firewall set --enabled false` ... vypne firewall (jako `service iptables stop`)  
`esxcli network ip connection list` ... seznam spojení (jako `netstat -an`)  

### Utility, reporty atd

[RVTools](http://www.robware.net/rvtools/) – Windows .NET2 aplikace na extrakci
dat z vCentra nebo ESX o virtuálních mašinách, síti atd.  

### Ladění výkonu, performance tuning

[Doporučené nastavení RHEL na virtualizacích](https://access.redhat.com/solutions/5427)  
[Nastavení VMware pro optimalizaci IO výkonu](http://www.raxco.com/user_data/white_papers/Getting_More_VMware_Performance_from_Fewer_IO_Requests.pdf)  

### ovftool

[OVFtool](https://www.vmware.com/support/developer/ovf/ovf10/ovftool_10_userguide.pdf) – příkazový nástroj na export/import VM/template, prohlížení/konverzi OVF/OVA/VMX/VMDK a jiné aktivity  
`ovftool` [`--help debug`](https://www.virtuallyghetto.com/2013/08/quick-tip-useful-ovftool-debugging.html) ... nápověda  

### PowerShell vCenter PowerCLI

`Add-PSSnapin VMware.VimAutomation.Core` ... aktivuje modul pro vCenter  
`Connect-VIServer localhost -User uzivatel -Password heslo` ... přihlásí se do vCentra  
`Get-VM volume-e4544d03-fd0d-4e25-9600-39c2b9d2c6a6 |` [`Get-HardDisk`](https://www.vmware.com/support/developer/PowerCLI/PowerCLI41U1/html/Get-HardDisk.html) `| Format-List` ... seznam disků dané VM  
`Get-VM -name server | select -expandProperty ExtensionData` ... ukáže rozšířující údaje o VM  
`Get-VM volume-e4544d03-fd0d-4e25-9600-39c2b9d2c6a6 | Get-Datacenter` ... ukáže, v jakém datacentru je VM  
`Get-VM SERVER | get-cluster` ... ukáže, v jakém clusteru je SERVER  
`Get-VM SERVER | get-datastore` ... ukáže, v jakém datastore je SERVER  
`Get-VM volume-e4544d03-fd0d-4e25-9600-39c2b9d2c6a6 | Get-View` ... informace o VM  
`Get-VM SERVER | %{(Get-View $_.Id).config.uuid}` ... UUID  
`Get-VM SERVER | %{(Get-View $_.Id).config.Name}` ... jméno viditelné v klientovi a WEB UI  
`Get-VM SERVER | Suspend-VM` ... uspí VM  
`Get-VM SERVER | Stop-VM` ... vypne VM  
`Get-VM SERVER | Start-VM` ... nastartuje VM  
`Get-VM SERVER | Move-VM -Destination (Get-VMHost MujHostServer)` ... přesune VM na jiný ESX  
`Get-VM SERVER | Move-VM -datastore (Get-datastore "MujDatastore")` ... [svMotion](http://www.virtu-al.net/2009/06/11/storage-vmotion-the-powercli-way/) – přesun na jiný datastore (je potřeba VMware tools na VM)  
[`Move-VM`](https://pubs.vmware.com/vsphere-51/index.jsp?topic=%2Fcom.vmware.powercli.cmdletref.doc%2FMove-VM.html) `-VM (Get-VM -Name MyVM) -Destination (Get-Folder -Name "Vyvoj")` ... přesun VM do jiné vCenter složky  
`Move-VM -VM (Get-VM -Name MyVM) -Destination (Get-ResourcePool -Name "Produkce")` ... přesun VM do jiného resource poolu  
`Get-VM SERVER | Remove-VM` ... smaže VM  
`Get-Cluster` ... seznam clusterů  
`Get-Inventory` ... inventář všech vCenter objektů (VM, Template, Resource poolů, clusterů, ...)  
`Get-ScsiController -vm $a | fl`  
`Get-VMHost` ... seznam všech hostovacích mašin  
`Get-Datastore -VMHost mo2vsfx` ... vylistuje datastory  
`Get-DatastoreCluster` ... vylistuje datastore clustery  
[`Get-ResourcePool`](https://www.vmware.com/support/developer/PowerCLI/PowerCLI41U1/html/Get-ResourcePool.html) ... seznam Resource poolů (skupiny v Clusteru s daným množstvím CPU a MEM)  
`get-vm SERVER | new-snapshot -Name "Demo" -Description "popis" -Quiesce -Memory` ... pořídí kompletní snapshot (i paměti)  
`get-snapshot -vm SERVER` ... seznam snapshotů  
`set-vm -VM SERVER -Snapshot $snap -whatif` ... restore ze snapshotu  
`get-snapshot -name Demo -VM SERVER | remove-snapshot` ... smazání snapshotu  

`Get-PowerCLIVersion` ... verze PowerCLI  
`Get-PSSnapin -name VMware.VimAutomation.Storage` ... aktivuje PowerCLI pro Storage  
`Get-PSSnapin -name VMware* | ft` ... vylistuje VMware snapiny  
`C:\Program Files (x86)\VMware\Infrastructure\vSphere PowerCLI\Modules` ... snapiny PowerCLI  
`Get-Module -ListAvailable` ... ukáže použitelné snapiny v aktuálním adresáři  
`[Environment]::GetEnvironmentVariable("PSModulePath")` ... cesta ke známým snapinům  
`get-vm a | get-harddisk` ... (VMware.VimAutomation.ViCore.Impl.V1.VirtualDevice.FlatHardDiskImpl)  

### Import/export VM

`Set-Template $template -ToVM -confirm:$False` ... převede Template na VM  
`Get-VM -Name "test VM" | Export-VApp -Destination "C:\Template\" -Format Ova` ... uloží vypnuté VM do souboru OVA  
`Get-VM -Name $template | Set-VM -ToTemplate -Confirm:$false` ... převede VM na Template  

### Disky

[`Get-HardDisk`](https://www.vmware.com/support/developer/PowerCLI/PowerCLI41U1/html/Get-HardDisk.html) `-VM VM` ... vylistuje disky virtuální mašiny  
`Get-HardDisk -Datastore "Storage1" -DatastorePath "[Storage1] myVM/"` ... vylistuje disky z datastoru v cestě  
[`Set-HardDisk`](https://www.vmware.com/support/developer/PowerCLI/PowerCLI41U1/html/Set-HardDisk.html) `-HardDisk $harddisk -Datastore $datastore` ... přesune disk na jiný datastore  
`Set-HardDisk -HardDisk $harddisk -CapacityKB` ... rozšíří disk na požadovanou velikost  
`VMware.VimAutomation.Storage` ... snapin pro práci se storage policy atd.  
[`Get-SpbmStoragePolicy`](http://pubs.vmware.com/vsphere-5-5/index.jsp?topic=%2Fcom.vmware.powercli.cmdletref.doc%2FGet-SpbmStoragePolicy.html) `-Name "MojePolicy"` ... vypíše storage policy MojePolicy  

#### Namountování Datastore jako Windows disk

`$vmxPath = $vm.ExtensionData.Config.Files.VmPathName` ... extrakce cesty k VMX souboru pro VM `$vm`  
`$ds = Get-Datastore -Name $vmxPath.Split(']')[0].TrimStart('[')` ... extrahuje název DS  
`New-PSDrive -Name DS -PSProvider VimDatastore -Root '\' -Location $ds > $null` ... namountuje DS  
`cd DS:/$($vm.Name)/`  
`C:`  
`Remove-PSDrive -Name DS -Confirm:$false` ... odmountování  

### VMware VI SDK API

Specifikace objektů: [VirtualDiskManager](http://pubs.vmware.com/vi-sdk/visdk250/ReferenceGuide/vim.VirtualDiskManager.html)
[Datacenter](http://www.vmware.com/support/developer/vc-sdk/visdk400pubs/ReferenceGuide/vim.Datacenter.html),
[HostSystem](http://www.vmware.com/support/developer/vc-sdk/visdk400pubs/ReferenceGuide/vim.HostSystem.html),
[HardwareInfo](http://www.vmware.com/support/developer/vc-sdk/visdk400pubs/ReferenceGuide/vim.host.HardwareInfo.html),
[VirtualMachine](http://www.vmware.com/support/developer/vc-sdk/visdk400pubs/ReferenceGuide/vim.VirtualMachine.html), ...  

[sdk40programmingguide.pdf](https://www.vmware.com/support/developer/vc-sdk/visdk400pubs/sdk40programmingguide.pdf)
[vsdk_prog_guide_5_5.pd](http://pubs.vmware.com/vsphere-5-5/topic/com.vmware.ICbase/PDF/vsdk_prog_guide_5_5.pdf )

Knihovny implementující API:
[Perl](https://gist.github.com/mintsoft/35859c8ed3ce33bfe9d4), [rbvmomi](https://gist.github.com/mintsoft/35859c8ed3ce33bfe9d4), [pyvmomi](https://github.com/vmware/pyvmomi), [Perlova ukazka](https://gist.github.com/mintsoft/35859c8ed3ce33bfe9d4), [esxi-control v Perlu](https://github.com/seblucas/www-blog/blob/master/content/blog/esxi-control.md), [vSphere VI Java API](http://pierrelx.com/19/), [2, [[https://github.com/chef-partners/knife-vsphere|knife implementace SDK api](http://vijava.sourceforge.net/doc/getstarted/tutorial.htm)]]

`curl https://IP/sdk/vimServiceVersions.xml` ... podporované verze SDK API  

Bash prototyp:

```bash
cat run.sh
curl -c c.cookies -b c.cookies -s -k --header 'Content-Type: text/xml; charset="utf-8"' --header 'SOAPAction: "urn:internalvim25/5.5"' --header 'Connection: Keep-Alive' --keepalive-time 5 --data @t_session.xml https://${VCENTER_IP}/sdk/

POST_DATA=`cat t_login.xml | sed -e "s:#USER:$VUSER:" -e "s:#PASSWD:$VPASSWD:"`

curl -c c.cookies -b c.cookies -k -s --header 'Content-Type: text/xml; charset="utf-8"' --header 'SOAPAction: "urn:internalvim25/5.5"' --data "$POST_DATA" https://${VCENTER_IP}/sdk

ROOT_FOLDER=`curl -c c.cookies -b c.cookies -k --header 'Content-Type: text/xml; charset="utf-8"' --header 'SOAPAction: "urn:internalvim25/5.5"' -s --data @t_session.xml https://${VCENTER_IP}/sdk | xmllint --xpath "string(//*[name()='rootFolder'])" -`

POST_DATA=`cat t_folder_child.xml | sed -e "s:#FOLDER:$ROOT_FOLDER:"`

DC=`curl -c c.cookies -b c.cookies -k --header 'Content-Type: text/xml; charset="utf-8"' --header 'SOAPAction: "urn:internalvim25/5.5"' -s --data "$POST_DATA" https://${VCENTER_IP}/sdk | xmllint --xpath "string(//*[name()='ManagedObjectReference'])" -`

POST_DATA=`cat t_datacenter_name.xml | sed -e "s:#DC:$DC:"`

DC_NAME=`curl -c c.cookies -b c.cookies -k --header 'Content-Type: text/xml; charset="utf-8"' --header 'SOAPAction: "urn:internalvim25/5.5"' -s --data "$POST_DATA" https://${VCENTER_IP}/sdk | xmllint --xpath "string(//*[name()='val'])" - `

POST_DATA=`cat t_datacenter_vmfolder.xml | sed -e "s:#DC:$DC:"`

DC_VMFOLDER=`curl -c c.cookies -b c.cookies -k --header 'Content-Type: text/xml; charset="utf-8"' --header 'SOAPAction: "urn:internalvim25/5.5"' -s --data "$POST_DATA" https://${VCENTER_IP}/sdk | xmllint --xpath "string(//*[name()='val'])" - `

POST_DATA=`cat t_folder_child.xml | sed -e "s:#FOLDER:$DC_VMFOLDER:"`

curl -c c.cookies -b c.cookies -k --header 'Content-Type: text/xml; charset="utf-8"' --header 'SOAPAction: "urn:internalvim25/5.5"' -s --data "$POST_DATA" https://${VCENTER_IP}/sdk > a.xml

NUMBER_OF=`cat a.xml | xmllint --xpath "count(//*[name()='ManagedObjectReference'] -`

for i in `seq 1 $NUMBER_OF`; do
  ENTRY_NAME=`cat a.xml | xmllint --xpath "string(//*[name()='ManagedObjectReference'][$i])" -`
  ENTRY_TYPE=`cat a.xml | xmllint --xpath "string(//*[name()='ManagedObjectReference'][$i]/@type)" -`
  echo $ENTRY_NAME $ENTRY_TYPE
  if test "$ENTRY_TYPE" = "VirtualMachine"; then
    POST_DATA=`cat t_vm_name.xml | sed -e "s:#VM:$VM:"`
    VM_NAME=`curl -c c.cookies -b c.cookies -k --header 'Content-Type: text/xml; charset="utf-8"' --header 'SOAPAction: "urn:internalvim25/5.5"' -s --data "$POST_DATA" https://${VCENTER_IP}/sdk | xmllint --xpath "string(//*[name()='val'])" - ` 
    POST_DATA=`cat t_vm_datastore.xml | sed -e "s:#VM:$VM:"`
    VM_DATASTORE=`curl -c c.cookies -b c.cookies -k --header 'Content-Type: text/xml; charset="utf-8"' --header 'SOAPAction: "urn:internalvim25/5.5"' -s --data "$POST_DATA" https://${VCENTER_IP}/sdk | xmllint --xpath "string(//*[name()='ManagedObjectReference'])" - `
    POST_DATA=`cat t_datastore_summary.xml | sed -e "s:#DS:$VM_DATASTORE:"`
    curl -c c.cookies -b c.cookies -k --header 'Content-Type: text/xml; charset="utf-8"' --header 'SOAPAction: "urn:internalvim25/5.5"' -s --data "$POST_DATA" https://${VCENTER_IP}/sdk > c.xml
    DS_NAME=`cat c.xml | xmllint --xpath "string(//*[name()='name'])" -`
    DS_URL=`cat c.xml | xmllint --xpath "string(//*[name()='url'])" -`
    DS_CAPACITY=`cat c.xml | xmllint --xpath "string(//*[name()='capacity'])" -`
    DS_FREESPACE=`cat c.xml | xmllint --xpath "string(//*[name()='freeSpace'])" -`
    DS_UNCOMMITED=`cat c.xml | xmllint --xpath "string(//*[name()='uncommitted'])" -`
    DS_MULTIPLEHOSTS=`cat c.xml | xmllint --xpath "string(//*[name()='multipleHostAccess'])" -`
    DS_TYPE=`cat c.xml | xmllint --xpath "string(//*[name()='type'])" -`
    echo $VM_NAME $VM_DATASTORE
  fi
done

# list of datastores:
# curl -c c.cookies -b c.cookies -v -k 'https://${VCENTER_IP}/folder?dcPath=DC'
# curl -c c.cookies -b c.cookies -v -k 'https://${VCENTER_IP}/folder?dcPath=CD&dsName=DS_CLUSTER_1'
# curl -c c.cookies -b c.cookies -v -k 'https://${VCENTER_IP}/folder/server0116?dcPath=DC&dsName=DS%255fCLUSTER%255f1'
```
