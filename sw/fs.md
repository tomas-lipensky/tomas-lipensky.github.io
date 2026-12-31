---
title: Veritas fs
---

## Odkazy

[info na Veritas Filesystem](http://www.datadisk.co.uk/html_docs/veritas/veritas_file_system.htm)  
[info na Veritas Filesystem](http://www.datadisk.co.uk/html_docs/veritas/veritas_filesystem.htm)  
[Veritas příkazy](http://www.datadisk.co.uk/html_docs/veritas/veritas_lvm.htm)  
[Veritas Volume Manager Cheat Sheet](http://www.datadisk.co.uk/html_docs/veritas/veritas_lvm_cs.htm)  
[Veritas Volume Manager Tasks](http://www.datadisk.co.uk/html_docs/veritas/veritas_lvm_tasks.htm)  
[Using slices to create minimal rootdg](http://www.datadisk.co.uk/html_docs/veritas/veritas_simple_volume.htm)  
[Using slices to create minimal rootdg](http://www.datadisk.co.uk/html_docs/veritas/veritas_volume_simple_rootdg.htm)  
[info na Veritas VxVM remove](http://www.datadisk.co.uk/html_docs/veritas/Veritas_VM_remove.htm)  
[Veritas VXDMP](http://www.datadisk.co.uk/html_docs/veritas/veritas_vxdmp.htm)  
[Veritas VxVM cheat sheet](http://www.blacksheepnetworks.com/security/resources/veritas/veritas_lvm_cs.htm)  

## LVM

[`vxdg`](http://docs.hp.com/en/B9106-90008/vxdg.1M.md) ... spravuje Volume Manager diskové skupiny (disk groups)  
`vxassist make vol01 50m` ... vytvoří Volume vol01 o velikosti 50m  
`vxassist -g newDG make vol02 2g layout=raid5,nolog A2 A4 A5` ... vytvoří Volume vol02 typu raid-5 o velikosti 2g  
`vxassist help showattr` ... help  
`vxdg init newdg` ... inicializuje novou diskovou skupinu newdg  
`vxdg init newDG ndg-01=c0t0d0 ndg-02=c0t1d0` ... inicializuje DG newDG a přidá disky  
`vxdg list` ... seznam diskových skupin  
`vxdg adddisk newDG ndg-03=c2t5d0` ... přidá disk do DG  
`vxdg rmdisk newDG ndg-03` ... odebere disk z DG  
`vxdg deport newDG` ... exportuje diskovou skupinu  
`vxdg import newDG` ... importuje diskovou skupinu  
`vxdg destroy` ... zruší diskovou skupinu  
`vxdg -g newDG free` ... volné místo na discích  
`vxdisk list` ... seznam dostupných disků  
`vxdisk -g newDG list` ... seznam disků ve skupině newDG  
`vxdisk -o alldgs list` ... seznam všech DG, i těch exportovaných  
`vxdisk -s list` ... seznam LUNů  
`vxdiskadm` ... interaktivní správa LVM  
`vxdisksetup -v`  
`vxdisksetup -i c2t0d0 format=sliced` ... inicializuje disk k použití ve VxVM, ale nepřidá do diskové skupiny (zapíše data do private region)  
`vxdiskunsetup -C c2t3d0` ... odebere disk z Veritas kontroly – smaže data v private region  
`vxedit -g newDG rename ndg-01 newDG-disk01` ... přejmenuje disk  
`vxedit -g newDG set nohotuse=on ndg-01` ... nastaví nohotuse  
`vxevac -g newDG ndg-01 ndg-03` ... evakuace dat např. před výměnou disku  
`vxprint -Aht` ... seznam disků a LV  
`vxprint -g newDG` ... seznam komponent DG newDG  
`vxdisk list` ... seznam PV  

`vxupgrade -n 4 /mount_point` ... online update Veritas 3 na Veritas 4  
`vxfsconvert` ... offline verze updatu Veritasu  

`/etc/default/vassist`

### [Zvětšení](http://prefetch.net/blog/index.php/2007/04/14/resizing-veritas-volumes-with-vxresize/) fs

df -k | grep actdb1
/dev/vx/dsk/datadg/appsactubd1 379584512 365269618 13431842    97%    /apps/actuate8  
vxdg free | grep datadg
/etc/vx/bin/vxresize -F vxfs -g datadg actdb1 +1
