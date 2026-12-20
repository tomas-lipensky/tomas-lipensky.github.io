
## odkazy
[info na Veritas Filesystem](http://www.datadisk.co.uk/html_docs/veritas/veritas_file_system.htm)
[info na Veritas Filesystem](http://www.datadisk.co.uk/html_docs/veritas/veritas_filesystem.htm)
[Varitas prikazy](http://www.datadisk.co.uk/html_docs/veritas/veritas_lvm.htm)
[Veritas Volume Manager Cheet Sheet](http://www.datadisk.co.uk/html_docs/veritas/veritas_lvm_cs.htm)
[Veritas Volume Manager Tasks](http://www.datadisk.co.uk/html_docs/veritas/veritas_lvm_tasks.htm)
[Using slices to create minimal rootdg](http://www.datadisk.co.uk/html_docs/veritas/veritas_simple_volume.htm)
[Using slices to create minimal rootdg](http://www.datadisk.co.uk/html_docs/veritas/veritas_volume_simple_rootdg.htm)
[info na Veritas VxVM remove](http://www.datadisk.co.uk/html_docs/veritas/Veritas_VM_remove.htm)
[Veritas VXDMP](http://www.datadisk.co.uk/html_docs/veritas/veritas_vxdmp.htm)
[Veritas VxVM cheat sheet](http://www.blacksheepnetworks.com/security/resources/veritas/veritas_lvm_cs.htm)  

## lvm

[vxdg](http://docs.hp.com/en/B9106-90008/vxdg.1M.md) .. Spravuje Volume Manager diskove skupiny (disk groups)
vxassist make vol01 50m ... vytvori Volume vol01 o velikosti 50m
vxassist -g newDG make vol02 2g layout=raid5,nolog A2 A4 A5 ... vytvori Volume vol02 typu raid-5 o velikosti 2g
vxassist help showattr ... help
vxdg init newdg ... iniciuje novou diskovou skupunu newdg
vxdg init nevDG ndg-01=c0t0d0 ndg-02=c0t1d0 ... iniciuje DG nevDG a prida disky
vxdg list ... seznam diskovych skupin
vxdg adddisk newDG ndg-03=c2t5d0 ... prida disk do DG
vxdg rmdisk newDG ndg-03 ... odebere disk z DG
vxdg deport newDG ... exportuje diskovou skupinu
vxdg import newDG ... importuje diskovou skupinu
vxdg destroy ... zrusi diskovou skupinu
vxdg -g newDG free ... volne misto na discich
vxdisk list ... seznam dostupnych disku
vxdisk -g nevVG list ... seznam disku ve skupine newDG
vxdisk -o alldgs list ... seznam vsech DGs, i tech exportovanych
vxdisk -s list ... seznam LUNu  
vxdiskadm ... interaktivni sprava LVM
vxdisksetup -v
vxdisksetup -i c2t0d0 format=sliced ... iniciuje disk k pouziti ve VVM, ale neprida do Diskove skupiny (zapise data do private region)
vxdiskunsetup -C c2t3d0 ... odebere disk z Veritas kontroly - zmaze data v private regoin
vxedit -g newDG rename ndg-01 newDG-disk01 ... prejmenuje disk
vxedit -g newDG set nohotuse=on ndg-01 ... nastavi nohotuse
vxevac -g newDG ndg-01 ndg-03 ... evakuace dat napr. pred vymenou disku
vxprint -Aht ... Seznam disku a LV
vxprint -g newDG ... seznam komponent DG newDG
vxdisk list ... Seznam PV

vxupgrade -n 4 /mount_point ... online update veritas 3 na veritas 4
vxfsconvert ... offline verze update veritasu

/etc/default/vassist

#### [Zvetseni](http://prefetch.net/blog/index.php/2007/04/14/resizing-veritas-volumes-with-vxresize/) fs
df -k | grep actdb1
<i>/dev/vx/dsk/datadg/appsactubd1 379584512 365269618 13431842    97%    /apps/actuate8</i>
vxdg free | grep datadg
/etc/vx/bin/vxresize -F vxfs -g datadg actdb1 +1
