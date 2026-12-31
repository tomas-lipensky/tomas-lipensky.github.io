---
title: LINUX – Virtuální počítače
---

* Pro virtualizaci W2012, W10, W8 je potřeba zapnout ochranu paměti v biosu, jinak se OS nespustí.
* Při konverzi obrazu z VMWare do KVM se změní SATA řadič na IDE. [Je třeba řadič změnit](https://rbgeek.wordpress.com/2013/08/13/converting-a-vmware-workstation-virtual-machine-to-kvm/), jinak nenastartuje systém, hlavně Windows

## KVM

### KVM - Kernel Based Virtual Machine

balíčky: `kvm virt-manager libvirt libvirt-python python-virtinst`  

[KVM home page](http://www.linux-kvm.org/page/Main_Page)  
[How to create KVM machine on F14](http://www.howtoforge.com/virtualization-with-kvm-on-a-fedora-14-server)  
`lsmod | grep kvm`  
`modprobe kvm`  
`modprobe kvm-intel`  
`kvm-img create fedora15.img 15G` ... vytvoří image soubor  
`kvm -hda ubuntu.qcow -vga std` ... spustí VM  
`kvm -m 768 -boot d -cdrom ~/iso/Fedora-15-x86_64-DVD.iso -hda fedora15.img &` ... namontuje CD/DVD z iso souboru  
`virt-viewer -c qemu:///system KVM_Windows_7-KVM` ... spustí prohlížeč konzole (i grafické) virtuálního stroje  
`virt-manager` ... správce virtuálních strojů  
/usr/libexec/qemu-kvm -name KVM_Windows_7-KVM -S -M rhel6.3.0 -cpu SandyBridge,+erms,+smep,+fsgsbase,+rdrand,+f16c,+osxsave,+pcid,+pdcm,+xtpr,+tm2,+est,+smx,+vmx,+ds_cpl,+monitor,+dtes64,+pbe,+tm,+ht,+ss,+acpi,+ds,+vme,-nx -enable-kvm -m 2528 -smp 2,sockets=2,cores=1,threads=1 -uuid bfe1da6a-0f39-4045-a7a8-4fc57791a907 -smbios type=0,vendor=LENOVO,version=G1ET41WW (1.16 ),date=05/25/2012,release=1.16 -smbios type=1,manufacturer=LENOVO,product=2350B58,version=ThinkPad T430,serial=PB19T9T,sku=LENOVO_MT_2350,family=ThinkPad T430 -nodefconfig -nodefaults -chardev socket,id=charmonitor,path=/var/lib/libvirt/qemu/KVM_Windows_7-KVM.monitor,server,nowait -mon chardev=charmonitor,id=monitor,mode=control -rtc base=localtime -no-shutdown -device ich9-usb-ehci1,id=usb,bus=pci.0,addr=0x8.0x7 -device ich9-usb-uhci1,masterbus=usb.0,firstport=0,bus=pci.0,multifunction=on,addr=0x8 -device ich9-usb-uhci2,masterbus=usb.0,firstport=2,bus=pci.0,addr=0x8.0x1 -device ich9-usb-uhci3,masterbus=usb.0,firstport=4,bus=pci.0,addr=0x8.0x2 -device virtio-serial-pci,id=virtio-serial0,bus=pci.0,addr=0x5 -drive file=/var/lib/libvirt/images/KVM_Windows_7-KVM.qcow2,if=none,id=drive-virtio-disk0,format=qcow2,cache=writeback -device virtio-blk-pci,scsi=off,bus=pci.0,addr=0x6,drive=drive-virtio-disk0,id=virtio-disk0,bootindex=1 -drive if=none,media=cdrom,id=drive-ide0-1-0,readonly=on,format=qcow2 -device ide-drive,bus=ide.1,unit=0,drive=drive-ide0-1-0,id=ide0-1-0 -netdev tap,fd=22,id=hostnet0,vhost=on,vhostfd=23 -device virtio-net-pci,netdev=hostnet0,id=net0,mac=52:54:00:1a:93:59,bus=pci.0,addr=0x3 -chardev pty,id=charserial0 -device isa-serial,chardev=charserial0,id=serial0 -chardev pty,id=charchannel0 -device virtserialport,bus=virtio-serial0.0,nr=1,chardev=charchannel0,id=channel0,name=arbitrary.virtio.serial.port.name -chardev spicevmc,id=charchannel1,name=vdagent -device virtserialport,bus=virtio-serial0.0,nr=2,chardev=charchannel1,id=channel1,name=com.redhat.spice.0 -device usb-tablet,id=input0 -spice port=5900,addr=127.0.0.1,disable-ticketing,seamless-migration=on -vga qxl -global qxl-vga.ram_size=67108864 -global qxl-vga.vram_size=67108864 -device intel-hda,id=sound0,bus=pci.0,addr=0x4 -device hda-duplex,id=sound0-codec0,bus=sound0.0,cad=0 -chardev spicevmc,id=charredir0,name=usbredir -device usb-redir,chardev=charredir0,id=redir0,bus=usb.0,port=3 -chardev spicevmc,id=charredir1,name=usbredir -device usb-redir,chardev=charredir1,id=redir1,bus=usb.0,port=4 -chardev spicevmc,id=charredir2,name=usbredir -device usb-redir,chardev=charredir2,id=redir2,bus=usb.0,port=5 -chardev spicevmc,id=charredir3,name=usbredir -device usb-redir,chardev=charredir3,id=redir3,bus=usb.0,port=6 -device virtio-balloon-pci,id=balloon0,bus=pci.0,addr=0x7
 ... spuštění VM s parametry  
`guestmount -c qemu:///system -d Virtual_Client_for_Linux_Windows_7-KVM -m /dev/sda2 --rw /tmp/mount/` ... namontování disku z virtuální mašiny na hostitelskou  
`guestmount -a /var/lib/libvirt/images/xenserver.qcow2 -m /dev/sda1 /mnt` ... namontuje qcow2 image  
`mount -o loop rawimage.img /mnt/tmp` ... namontuje raw image  
`kpartx -l /var/lib/libvirt/images/guest1.img` ... vylistuje partitions v obrazu  
`kpartx -a /var/lib/libvirt/images/guest1.img` ... vytvoří loopback zařízení v /dev/mapper k partition v obrazu  
`mount -o loop /dev/mapper/loop0p1 /mnt/tmp` ... namontuje partition  
`vgscan` ... nadetekuje nové PV a VG  
`vgchange -ay VolGroup00` ... aktivuje VG  
`kpartx -d /var/lib/libvirt/images/guest1.img` ... zruší mapování loop zařízení k obrazu  
`virsh -c qemu:///system list --all` ... vylistuje všechny virtuální mašiny  
`qemu-img convert winxp.vmdk -O qcow2 /var/lib/libvirt/images/winxpvm.img` ... překonvertuje vmdk diskový kontejner na formát qcow2  
`qemu-img convert -f raw disk.raw -O qcow2 disk.qcow2` ... převede raw formát na qcow2  
`ls -l /etc/libvirt/qemu/`  
`virt-install -n MDMCSedu --os-type=Linux --ram=2048 --vcpus=2 --import --disk path=/var/lib/libvirt/images/CentOS-7-edu.img,bus=virtio --network bridge:virbr0 --force`  
`virsh console myRHELVM1` ... připojí se na konzoli  
`virsh dominfo myRHELVM1` ... informace o VM  
`virt-top` ... informace o systémových prostředcích, co berou VM  
`virsh start MDMCS` ... spustí VM MDMCS  
`virsh shutdown MDMCS` ... pošle signál k zastavení VM  
`virsh destroy VM` ... okamžitě vypne VM  

## LXC – Linux Container

`lxc-create -n web1 -t ubuntu`  
`lxc-start -n web1 -d`  
`lxc-attach -n web1`  
`lxc-ls --fancy` ... seznam kontejnerů  

## libvirt

Je potřeba podpora virtualizace v jádru, viz sekce KVM a XEN

`service libvirtd start/stop/status` ... virtualizační služba  
`pygrub /dev/VolGroup00/wspd` ... bootloader pro virtuální mašiny  
`virsh shutdown MACHINE` ... vypne virtuální stroj MACHINE  
`virsh start MACHINE` ... zapne virtuální stroj MACHINE  
`virt-install -n VirtFed11 -r 512 -f /dev/vgTL/LV.virtFed12 -l http://mirror.karneval.cz/pub/fedora/releases/11/Fedora/i386/os -w network:default` ... vytvoří virtuální stroj, 512 MB RAM, disk – LV.virtFed12, instalace z dané adresy  
`virt-manager` ... grafická správa, ovládání a vytváření virtuálních strojů  
`virt-viewer MACHINE` ... otevře okno s pohledem na obrazovku virtuálního stroje MACHINE  
`virsh -c qemu:///system list` ... seznam virtuálních strojů  
`virt-install --connect qemu:///system -n vm10 -r 512 --vcpus=2 -f ~/vm10.qcow2 -s 1 -c /mnt/auto/win/Y82583/zip/CentOS-5.5-i386-netinstall.iso --vnc --noautoconsole --os-type linux --os-variant debianlenny --accelerate --hvm`

### XEN

balíčky: xen, virt-manager, xen-tools  
`grep flags /proc/cpuinfo` ... test, zda je tam přepínač „pae“  
`xm create wspd -n` ... vytvoří virtuální mašinu ze souboru wspd  
`xm create -c MACHINE` ... nechá vybrat z GRUBu při startu virtuálního stroje MACHINE  

## Virtual Box

[VirtualBox](http://www.virtualbox.org/) virtualizační řešení

### Instalace

`wget http://download.virtualbox.org/virtualbox/rpm/rhel/virtualbox.repo` ... instalace repo souboru  
`yum update` ... aktualizace jádra a balíčků  
`yum install binutils gcc make patch libgomp glibc-headers glibc-devel kernel-headers kernel-devel dkms` ... instalace závislostí  
`yum install VirtualBox-5.0` ... instalace VirtualBoxu  
`/etc/init.d/vboxdrv setup` ... konfigurace modulu jádra  

### Příkazy, konfigurace

`ls ~/VirtualBox\ VMs/` ... místo defaultních VM obrazů  

`VBoxManage clonehd disk.vdi disk.raw --format raw` ... naklonuje VBox disk na raw formát  
`VBoxManage createvm --name Centos-5.5-im5 --register` ... vytvoří nový profil virtuální mašiny a zapíše jej do konfigurace VM  
`VBoxManage createvdi -file /vm/HDD-Centos-5.5-im5.vdi -size=8000 -register` ... vytvoří oddíl pro disk o velikosti 8 GB a zapíše na disk  
`VBoxManage internalcommands sethduuid Centos-5.5-im5.vdi` ... změna UUID disku (nelze mít v repozitáři disku 2 disky se stejným UUID)  
`VBoxManage modifyvm Centos-5.5-im5 -hda HDD-Centos-5.5-im5` ... přidá virtuálnímu počítači HDD  
`VBoxManage modifyvm Centos-5.5-im5 -dvd /vm/Centos.iso` ... vloží do virtuální mechaniky DVD  
`VBoxManage modifyvm Centos-5.5-im5 --memory 512` ... změna VM – nastavení paměti na 512 MB  
`VBoxManage modifyvm Centos-5.5-im5 --acpi off` ... vypne ACPI  
`VBoxManage modifyvm Centos-5.5-im5 --boot1 dvd` ... první bootovací zařízení DVD  
`VBoxManage modifyvm Centos-5.5-im5 --nic1 bridged` ... nastavení 1. síťovky na typ bridged  
`VBoxManage modifyvm Centos-5.5-im1 --bridgeadapter1 eth0` ... spojí bridgovaný virtuální adaptér se síťovou kartou eth0  
`VBoxManage modifyvm Centos-5.5-im1 --macaddress2 0800276F3BB1` ... nastaví MAC adresu  
`VBoxManage openmedium dvd /vm/Centos.iso` ... zaregistruje ISO instalačního DVD  
`VBoxManage storagectl Centos-5.5-im5 --name SATA1 --add sata` ... přidá SATA řadič SATA1  
`VBoxManage storageattach Centos-5.5-im5 --storagectl SATA1 --port 0 --device 0 --type hdd --medium /mnt/vm/Centos-5.5-im5.vdi` ... k řadiči SATA1 připojí harddisk  
`VBoxManage showvminfo Centos-5.5-im5` ... ukáže nastavení VM Centos-5.5-im5  
`VirtualBox` ... grafický správce  
`VirtualBox --startvm Centos-5.5-im1` ... spustí obraz, vytvoří okno s konzolou  
`VBoxHeadless -s Centos-5.5-im1` ... spustí VM, ale nevytvoří okno s konzolou  
`VBoxTunctl -b -u scottro` ... pro uživatele scottro přidá virtuální síťovou kartu tap0 (pro bridge)  

[Migrace existujících Windows do VirtualBoxu](http://www.virtualbox.org/wiki/Migrate_Windows)  
[Guest addition pack](http://download.virtualbox.org/virtualbox/) ... Zkompiluje se do hostovaného OS – podpora sdílené schránky, grafické ovladače, sdílené adresáře, ...  
`mount -t vboxsf share ~/host` ... namontování sdíleného adresáře na hostiteli  
[Manuál pro VirtualBox](http://www.virtualbox.org/manual/)  
`xclip` ... program na ukládání schránky do souboru a čtení ze schránky ze souboru pro nefungující sdílenou schránku (`gclip` pro Windows)  

## VMware

[VMWare](http://www.vmware.com/cz/) virtualizační řešení

vmware-mount – montování vmware obrazu – balíček vmware-player, vmware-vix-disklib-distrib  
`vmware-mount -p CentOS-5.5-i386-virtual-machine-org.vmdk` ... ukáže jednotlivé oddíly obrazu  
`vmware-mount CentOS-5.5-i386-virtual-machine-org.vmdk /mnt/0` ... namontování obrazu  
`vmware-mount CentOS-5.5-i386-virtual-machine-org.vmdk 5 /mnt/5` ... namontování 5. oddílu obrazu  
`vmware-vdiskmanager -r fedora20-multi.vmdk -t 0 fedora20-uni.vmdk` ... převede multi-part diskový kontejner na jeden soubor  
`/etc/vmware/vmnet8/nat/nat.conf` ... definice síťového nastavení, včetně port forwardingu  

### Konverze vmware obrazu do VirtualBoxu

`vmware-vdiskmanager -r CentOS-5.5-i386-virtual-machine-org.vmdk -t 0 flattened.vmdk` ... sloučení vícesvazkového VMware obrazu do jednosvazkového  
`qemu-img convert flattened.vmdk -O raw rawfile.bin`  
`VBoxManage convertfromraw rawfile.bin CO.vdi`  

## Eucalyptus – cloud řešení z Ubuntu

`sudo euca_conf --no-rsync --discover-nodes` ... zapne node kontroler  
`cd ~/.euca; sudo euca_conf --get-credentials mycreds.zip; unzip mycreds.zip` ... získá kredence od node kontroleru  
`euca-describe-availability-zones verbose` ... ukáže virtuální počítače a jejich stav  
`euca-add-keypair mykey > ~/.euca/mykey.priv` ... generování SSH páru klíčů  
`euca-authorize default -P tcp -p 22 -s 0.0.0.0/0` ... povolí ssh tok ze všech míst  
`euca-run-instances emi-A1 -k mykey -t c1.medium` ... spustí image  
`watch -n5 euca-describe-instances` ... kontroluje stav instance, abychom věděli, kdy nastartovala  

## Odemknutí Windows virtuálního počítače (zapomenuté heslo)

`chntpw -l /tmp/mount/Windows/System32/config/SAM` ... vylistování účtů ve Windows  
`chntpw /tmp/mount/Windows/System32/config/SAM -u USER` ... vymaže heslo u uživatele  

## WINE

Funkční instalace .NET do WINE na [winehq.org](https://appdb.winehq.org/objectManager.php?sClass=version&iId=25478) projektu  
[winetricks](http://wiki.winehq.org/winetricks) ... instalace různých Windows programů pod WINE  
[instalace .NET](https://appdb.winehq.org/objectManager.php?sClass=version&iId=25478)  
`export WINEARCH=win32` ... nastaví Wine na 32-bitovou verzi  
`export WINEPREFIX=/home/tomas/.wine-teams/` ... změna kořenového adresáře pro wine  
`wineboot -u` ... aktualizuje prefix do aktuální konfigurace wine  
`wineboot` ... provedení restartu, zastavení a jiných operací WINE prostředí  
`winecfg` ... grafická konfigurace Wine  
`wineconsole` ... otevře dosové okno  
`wine uninstaller` ... odinstalace nainstalovaných programů  
`wine aaa.exe` ... spustí program aaa.exe ve wine  
`playconsole` ... grafický interface pro wine  

## Android - Anbox

[Instalace Anboxu](https://docs.anbox.io/userguide/install_kernel_modules.html)
