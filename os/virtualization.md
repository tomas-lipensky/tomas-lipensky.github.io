---
title: Virtualizace – Virtuální počítače
---

## KVM

Linux řešení – interní odkaz [lin-vpars.html](lin-vpars.html)

## libvirt

Linux řešení – interní odkaz [lin-vpars.html](lin-vpars.html)

## XEN

Linux řešení – interní odkaz [lin-vpars.html](lin-vpars.html)

## [VirtualBox](http://www.virtualbox.org/)

Linux příkazy na interním odkazu [lin-vpars.html](lin-vpars.html)

## [VMWare](http://www.vmware.com/cz/)

Linux příkazy na interním odkazu [lin-vpars.html](lin-vpars.html) a [esx.html](esx.html)

## Docker

## Eucalyptus – cloud solution from Ubuntu

`sudo euca_conf --no-rsync --discover-nodes` ... zapne node controller  
`cd ~/.euca; sudo euca_conf --get-credentials mycreds.zip; unzip mycreds.zip` ... získá kredence od node controlleru  
`euca-describe-availability-zones verbose` ... ukáže virtuální počítače a jejich stav  
`euca-add-keypair mykey > ~/.euca/mykey.priv` ... generování SSH páru klíčů  
`euca-authorize default -P tcp -p 22 -s 0.0.0.0/0` ... povolí SSH tok ze všech míst  
`euca-run-instances emi-A1 -k mykey -t c1.medium` ... spustí image  
`watch -n5 euca-describe-instances` ... kontroluje stav instance, abychom věděli, kdy nastartovala  

## [Vagrant](https://en.wikipedia.org/wiki/Vagrant_%28software%29)

Virtualizační konfigurátor nad jednotlivými virtualizačními řešeními.

## Virtuální stroje (počítače) – VM

VM s Internet Explorerem – https://dev.modern.ie/tools/vms/linux/t
