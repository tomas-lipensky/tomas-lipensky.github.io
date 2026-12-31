---
title: LINUX - Správa systému, uživatelé, balíčky, jádro, ...
---

## Externí odkazy

[Wiki o Linuxu](http://linuxvbashi.cz/doku.php) - Mirka  
StressLinux ([www.srtesslinux.org](http://www.stresslinux.org)) - distribuce pro testování HW  
[NSA - SELinux](https://www.nsa.gov/research/selinux/docs.shtml) - bezpečnostní doporučení NSA k SELinuxu  
[Guide to the Secure Configuration of RHEL5](https://www.nsa.gov/ia/_files/os/redhat/rhel5-guide-i731.pdf)  
[Red Hat Linux 5 Hardening Tips](http://www.nsa.gov/ia/_files/factsheets/rhel5-pamphlet-i731.pdf)  

## Runlevely

`runlevel` ... ukáže aktuální runlevel  
`init 5` ... přepne do levelu 5  

### Virtuální konzole

`chvt 1` ... přepne monitor do 1. konzole  

## Balíčky

### Debian, Ubuntu atd

`dpkg -i aaa.deb` ... nainstaluje balíček  
`dpkg -l` ... seznam všech balíčků  
`dpkg -l aaa` ... zjistí, zda je balíček nainstalovaný  
`dpkg -L aaa` ... vylistuje soubory nainstalovaného balíčku  
`dpkg -r aaa` ... odinstaluje balíček  
`dpkg -S /a/b` ... najde balíček, který vlastní tento soubor  
`apt-get install|remove|update|upgrade` ... vzdálená instalace balíčků a další služby  
`aptitude install|search|remove` ... vzdálené hledání, instalace balíčků a další služby  
`less /var/log/apt/history.log` ... historie příkazů apt  
`apt list -a linux-firmware` ... ukáže nainstalovaný a starší balíček  
`apt install linux-firmware=1.173` ... sníží verzi nainstalovaného balíčku  
`apt-mark hold linux-firmware` ... zafixuje verzi balíčku, nebude se upgradovat  
`apt-cache showpkg linux-firmware` ... ukáže údaje o balíčku  
`apt-cache policy linux-firmware` ... ukáže aktuální a dostupný balíček  

### Red Hat, Fedora, SUSE atd

`cat /etc/*-release; cat /etc/issue` ... distribuce a verze Linuxu  
`/etc/yum.repos.d/*.repo` ... definice repozitářů pro yum  
`createrepo` ... vytváří vlastní repozitář balíčků  
`md5sum` ... kontrola integrity pomocí algoritmu MD5  
`rpm -i abc.rpm` ... instalace balíčku  
`rpm -qf /bin/ls` ... ukáže, kterému balíčku náleží soubor /bin/ls  
`rpm -e abc` ... odstraní balíček abc  
`rpm -qa` ... vypíše všechny balíčky  
`rpm -qi BALICEK` ... podrobný výpis o balíčku BALICEK  
`rpm -qa --qf '%{NAME}-%{VERSION}:%{RELEASE}:%{SUMMARY}(%{LICENSE},%{ARCH}),%{PACKAGER}\n'` ... výpis vybraných informací o balíčcích  
`rpm -qa --qf '%{LICENSE}\n' | sort | uniq -c | sort -n` ... počet balíčků podle licence  
`rpm -i a.rpm` ... instalace a.rpm  
`rpm -U a.rpm` ... aktualizace balíčkem a.rpm  
`rpm -V a.rpm` ... ověření správnosti nainstalování a.rpm  
`rpm -Fvh --repackage *.rpm` ... vrátí zpět aktualizované balíčky  
`rpm -Fvh --test *.rpm` ... otestuje, zda bude upgrade balíčku v pořádku  
`rpm --eval "%{__find_requires}"` ... vylistuje proměnnou RPM __find_requires  
`rpm2cpio package_file.rpm | cpio -i --make-directories --preserve-modification-time` ... rozbalí jen soubory z RPM  
[`rpmbuild`](http://www.rpm.org/max-rpm-snapshot/rpmbuild.8.html) `-bp` [`package.spec`](http://www.rpm.org/max-rpm/s1-rpm-build-creating-spec-file.html) ... provede sekci %prep z definice akcí [pilotage.spec](pilotage.spec)  
[`rpmbuild -bc package.spec`](http://rpm5.org/docs/rpm-guide.html) ... provede sekci %build  
`rpmbuild -bb --target noarch` [`pilotage.spec`](pilotage.spec.html) ... provede sekci install a build a vytvoří balíček s kódem (bez zdrojových kódů) nezávislý na architektuře  
`rpmbuild -ba` ... vygeneruje RPM i source RPM  
`rpmbuild -bi package.spec` ... provede %install  
`rpmbuild -bl package.spec` ... provede „list check“ sekce %files - zkontroluje, že existují všechny soubory  
`~/.rpmmacros` ... definice adresářů pro rpmbuild  
`sha1sum` ... kontrola integrity pomocí SHA-1  
`yum -C search BALICEK` ... najde BALICEK, zda je v repozitářích, čte jen z cache  
`yum localinstall --nogpgcheck BALICEK` ... nainstaluje konkrétní balíček, buď z disku, nebo z internetu, nevyžaduje kontrolní součet GPG  
`yum install --downloadonly --downloaddir=/tmp -y telnet` ... pouze stáhne z repozitářů balíček telnet a uloží jej do /tmp. -y - automatické potvrzení. Pro tuto funkci musí yum obsahovat plugin yum-downloadonly.  
`dnf install @cinnamon-desktop -y` ... dnf je náhrada za yum. Instalace skupiny balíčků cinnamon-desktop  
`/var/lib/rpm/Packages` ... seznam všech RPM (Berkeley DB)  
[Oprava poškozené DB RPM](http://www.informatimago.com/linux/rpm-rebuilddb.html)  
[redhat-upgrade-tool](https://www.systutorials.com/docs/linux/man/8-redhat-upgrade-tool/) ... nástroj pro [online upgrade](https://www.techmilk.today/single-post/2017/07/14/Red-Hat-Upgrade-67-to-70-Online-Offline) RHEL 6 na RHEL 7 nebo [CentOS](https://linuxacademy.com/blog/linux/centos-7-upgrading-from-centos-6-x-in-place/)  

#### Repozitáře

`rpm --import /usr/share/doc/fedora-release-*/*GPG-KEY*`  
`rpm --import http://freshrpms.net/RPM-GPG-KEY-freshrpms`  
`rpm --import http://rpm.livna.org/RPM-LIVNA-GPG-KEY`  
`su -c "rpm -ivh http://rpm.livna.org/livna-release.rpm"` ... přidá repozitář Livna  
`rpm -ivh http://ftp-stud.fht-esslingen.de/pub/Mirrors/rpm.livna.org/livna-release.rpm"` ... mirror Livna  
`su -c "http://ftp.freshrpms.net/pub/freshrpms/fedora/linux/9/freshrpms-release/freshrpms-release-1.1-1.fc.noarch.rpm"` ... Freshrpms  
`curl "http://pgp.mit.edu:11371/pks/lookup?op=get&search=0x855099B249C8885A" | rpm --import --verbose -` ... PGP klíč k rpmfusion  
`rpm -ivh http://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-stable.noarch.rpm` ... rpmfusion  
`rpm -ivh http://download1.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-stable.noarch.rpm` ... rpmfusion  
`wget -q http://download.virtualbox.org/virtualbox/debian/oracle_vbox.asc -O- | rpm --import -` ... import PGP z VirtualBoxu  
[virtualbox repo](http://download.virtualbox.org/virtualbox/rpm/fedora/virtualbox.repo)  
[google chrome repo](http://repos.fedorapeople.org/repos/spot/chromium/fedora-chromium.repo)  
`rpm --import http://www.skype.com/products/skype/linux/rpm-public-key.asc` ... GPG klíč Skype  
`rpm -Uhv http://apt.sw.be/redhat/el5/en/i386/rpmforge/RPMS/rpmforge-release-0.5.2-2.el5.rf.i386.rpm` ... repozitář pro Red Hat RHEL 5  

### Snap

`snap list` ... seznam nainstalovaných balíčků  
`snap remove "core" --revision="6531"` ... smazání jedné (staré) verze balíčku core  
`snap info anbox` ... informace o balíčku anbox  
`snap search microsoft` ... hledání balíčků  
`snap refresh --list` ... aktualizace balíčků  
`snap help` ... nápověda  

## Uživatelé

`/etc/skel/` ... výchozí domovský adresář  
`/etc/default/useradd` ... nastavení výchozích parametrů pro useradd  
`/etc/login.defs` ... nastavení výchozích parametrů pro useradd (expirace, UID atd.)  
`authconfig --test|grep hashing` ... ukáže výchozí hashovací algoritmus  
`authconfig --passalgo=sha512 --update` ... změní výchozí hashovací algoritmus  
`chage` ... změna expirace účtu a hesla
`chage -d 0 uzivatel` ... expirace hesla = 0
`chgrp` ... změní skupinového vlastníka souboru  
`id root` ... ukáže informace o uživateli root  
`faillog -a` ... ukáže, jestli uživatel naposledy neuspěl při přihlašování  
`faillog -r -u aaa` ... vynuluje počítadlo u uživatele aaa  
`faillog -u aix2` ... ukáže počítadlo neúspěšných přístupů uživatele aix2  
`groupadd` ... vytvoří novou skupinu  
`groupmod` ... modifikuje skupinu (-n přejmenování, -A přidat uživatele, -g GID, -R odebrat uživatele, -p změna hesla atd.)  
`groupdel` ... smaže skupinu  
`groups` ... ukáže, kterých skupin je uživatel členem  
`gpasswd` ... mění, zamyká, odemyká a ruší heslo skupiny pro newgrp  
`getent` ... získává informace o uživatelích z jiných serverů  
`last` ... výpis posledních loginů  
`newgrp -l users` ... spustí nový shell a uživatel bude patřit jen do skupiny users  
`passwd aaa` ... změna hesla uživatele aaa  
`echo password | passwd --stdin username` ... změní heslo v příkazové řádce  
`openssl passwd -1 redhat123` ... vypíše hash hesla redhat123, dá se vložit do /etc/shadow  
`openssl passwd -1 -salt Etg2ExUZ redhat` ... totéž, určím sůl hesla  
`useradd` ... přidá uživatele  
`usermod` ... mění parametry uživatelů  
`usermod -G news aaa` ... přidá uživatele aaa do skupiny news  
`usermod -L aaa` ... zamkne uživatele aaa  
`usermod -p "" aaa` ... vynuluje heslo  
`userdel aaa` ... smaže uživatele aaa  

## Služby

`chkconfig` ... seznam služeb, které se spouštějí při startu  
`service sshd restart` ... restart služby sshd  
`/etc/init.d/sshd restart` ... jiný restart sshd  
`/etc/systemd/system/`[`*.service`](https://www.freedesktop.org/software/systemd/man/systemd.service.html) ... konfigurace služeb v systemd  
[`systemctl`](https://wiki.archlinux.org/index.php/systemd) `status firewalld` ... stav služby v init systému systemd  
`systemctl edit --force cognos.service` ... editace konfigurace služby systemd  
`systemctl daemon-reload` ... znovunačtení konfiguračních souborů  
`systemd-analyze` ... ukáže rychlost bootu  
`systemd-analyze blame` ... ukáže rychlost startu každé služby  
`systemctl suspend` ... uspí počítač  

## Jádro, start systému

`/usr/src/linux` ... symbolický odkaz na adresář, např. /usr/src/linux-2.6.11  
`/usr/include/linux`, `asm`, `asm-generic` ... hlavičky jádra  
`/usr/src/linux/Documentation/devices.txt` ... zařízení z /dev/  
`/etc/inittab` ... konfigurace spouštěče init v System V  
`/etc/init/*.conf` ... konfigurace spouštěče [Upstart](http://upstart.ubuntu.com/getting-started.html) v novějších Linuxech  
`initctl list` ... seznam služeb v Upstartu a jejich stav  
`initctl start prefdm` ... spuštění služby prefdm (grafický režim) v Upstartu  
`/sbin/mingetty /dev/tty8` ... vytvoří další konzoli na F8  
`/sbin/mingetty --autologin USR /dev/tty9` ... vytvoří další konzoli na F9 a automaticky přihlásí uživatele USR  
`make cloneconfig` ... vytvoří .config s aktuálním nastavením (/proc/config.gz)  
`make oldconfig` ... z .config starého jádra vyhodí nepoužívané volby a na nové se zeptá  
`make help` ... nápověda ke všem volbám  
`make bzImage` ... zkompiluje soubory jádra podle .config  
`make modules` ... zkompiluje soubory modulů  
`make` ... v 2.6 stačí make místo make bzImage, modules  
`make modules_install` ... nahraje moduly do adresáře /lib/modules/2.6.11  
`make install` ... nahraje jádro do /boot a provede mkinitrd  
`mkinitrd` ... vytvoří RAM disk, přidá moduly z /etc/sysconfig/kernel na RAM disk  
`cat /boot/initrd-2.2.16-3ext3.img | gunzip > /tmp/myimage` ... rozbalí inicializační RAM disk  
`mount /tmp/myimage /mnt/tmp -t ext2 -o loop=/dev/loop3` ... připojí inicializační RAM disk  
start jádra s parametry: `acpi=noirq,pci=route-irq,noirqbalance,biosirq`  
`sysctl -a` ... ukáže parametry jádra  
`sysctl -w net.ipv4.tcp_syncookies=1` ... změní parametr jádra  
`sysctl -p` ... načte nastavení jádra z /etc/sysctl.conf  
`BOOT: smt-enabled=on` ... zapnutí SMT na startovací řádce bootu jádra pro aktivaci SMT na P-Series  

## Dumpy

[Stručné slajdy o core dumpech](https://www.linkedin.com/feed/update/urn:li:activity:6951904189170020352?utm_source=linkedin_share&utm_medium=member_desktop_web)  
`gcore -o output.dump 1234` ... vytvoří dump procesu pro budoucí analýzu  
[`procdump`](https://github.com/sysinternals/) ... další program pro [core](https://man7.org/linux/man-pages/man5/core.5.html) dumpy  
`apt install $(uname -r)-dbg linux-headers-$(uname -r)` ... image jádra se symboly  
`apt install kdump-tools kexec-tools`  
`echo 1 > /proc/sys/kernel/sysrq` ... povolí Magic SysRq  
`echo c > /proc/sysrq-trigger` ... manuální metoda generování core dumpu jádra  
`/var/crash` ... nacházejí se zde dumpy  
`/usr/lib/debug` ... nacházejí se zde symboly pro debug  
`apt install crash`  

## Moduly do jádra

[Pěkný popis](http://www.tldp.org/LDP/lkmpg/2.6/html/x44.html), jak programovat, kompilovat a přidávat moduly do jádra

`/etc/sysctl.conf` ... nastavení parametrů jádra (více viz kernel-doc)  
`/etc/sysconfig/kernel` ... nastavení modulů v distribucích typu Red Hat  
`lsmod` ... seznam modulů  
`insmod ext3` ... načte modul ext3 do jádra (paměti)  
`modinfo mii` ... informace o modulu mii, včetně parametrů pro modprobe.conf  
`modprobe fan` ... načte modul fan do jádra včetně závislostí  
`modprobe -r fan` ... odebere modul fan z jádra  
`rmmod fan` ... odebere z jádra modul fan  
`/etc/modprobe.conf` ... nastavení modulů, které se načítají při startu  
`/lib/modules/$(uname -r)` ... moduly jádra  
`/proc/modules` ... moduly jádra (lsmod)  

## Firmware

`lspci -nnk` ... identifikace PCI zařízení - vezmu si číslo PCI, např. 02:00.1, i název modulu  
`dmesg | grep 02:00.0` ... identifikace firmwaru, např. iwlwifi a verze firmwaru, která se použije  
`modinfo iwlwifi | grep 8265` ... identifikuje firmware, který se použil pro mou kartu Intel Dual Band Wireless AC 8265  
`ls /lib/firmware/*ucode | grep 8265` ... firmware dostupný na disku  
[Skript pro detekci maximální verze firmwaru podporované danou verzí jádra](https://github.com/LibreELEC/iwlwifi-firmware/blob/master/synciwl.sh)  

## Zařízení /dev

`/dev/vcs?` ... obsah obrazovky virtuálních konzolí tty? (Alt-F?)  
`cat /dev/vcs1` ... vypíše konzoli 1  
`/dev/tty?` ... zařízení jednotlivých virtuálních konzolí (obrazovek)  
`mkfifo /tmp/aaa; cat /etc/passwd > /tmp/aaa` ... vytvoří virtuální vstupní/výstupní zařízení a pošle do něj seznam uživatelů, čeká, až si to jiný proces přečte  

## Hardware

`biosdecode` ... vylistuje informace z BIOSu  
`dmidecode` ... dotazování SMBIOSu či DMI BIOSu - S/N, typ paměti, BIOSu atd.  
`ownership` ... dotazování na Compaq BIOS  
`vpddecode` ... dotazování na VPD (Vital Product Data) i IBM strojů  
`/etc/`[`udev`](http://www.abclinuxu.cz/blog/vejsplechty/2008/1/mini-howto-psani-udev-pravidel)`/` ... nastavení udev  
`udevadm info --export-db` ... výpis informací o zařízeních z udev  
`udevadm info --query=path --name=sr0` ... ukáže cestu k zařízení /dev/sr0  
`udevadm info --query=all --name=sr0` ... ukáže všechny informace o zařízení  
`udevadm trigger` ... provede znovu nadefinované akce v udev pro detekovaná zařízení  
`udevadm test` ... provede test, co se stane po vložení zařízení  
[`/etc/udev/rules.d/55-name_of_device.rules`](http://reactivated.net/writing_udev_rules.html) ... nastavení pravidel pro dané zařízení či skupinu zařízení  
`kudzu --probe` ... detekce hardwaru - ukáže podrobný popis detekovaného zařízení  
`lsdev` ... zobrazí nastavená zařízení  
`lsscsi` ... zobrazí zařízení SCSI  
`lspci` ... ukáže zařízení PCI  
`lshal` ... podrobně vylistuje zařízení počítače  
`lshw` ... velmi podrobný výpis informací o HW jako kudzu nebo dmidecode  
`lspcmcia` ... ukáže zařízení PCMCIA  
`lsusb` ... vylistuje zařízení USB  
`hal-device` ... výpis zařízení  
`/dev/MAKEDEV /dev/sdai` ... kernel 2.4 - vytvoří soubor zařízení pro sdai  
`mknod` ... vytvoří soubor pro speciální zařízení (soubor v /dev)  
`echo 'auto' > '/sys/bus/pci/devices/0000:00:1f.5/power/control'` ... nastaví automatickou správu napájení (šetří energii)  
`echo '1' > '/sys/module/snd_hda_intel/parameters/power_save'` ... zapne šetření energie  
`echo 15 > /sys/devices/system/cpu/cpu7/power/energy_perf_bias` ... nastaví úsporný režim pro 8. vlákno procesoru  
`echo mem > /sys/power/state` ... uspí počítač (suspend)  
`on_ac_power` ... vrátí 0, pokud je napájení, 1 pokud systém jede z baterie  
`procinfo` ... informace o paměti, IRQ, systému  
`sosreport` ... posbírá informace o stroji a systému pro podporu Red Hat  
`/proc/interrupts` ... IRQ  
`/proc/ioports` ... I/O  
`/proc/partitions` ... rozdělení disků  
`/proc/scsi/scsi` ... zařízení SCSI  
`/proc/devices` ... zařízení v počítači  
`/proc/bus/*/devices` ... zařízení v počítači  

## Síťová zařízení

Wi-Fi karty, síťové karty, modemy, ... [lin-net](lin-net)  

## Sledování systému, výkonu a stability (selhání systému)

`free` ... využití paměti  
`mpstat 2 4` ... využití CPU, 4 testy po 2 sekundách  
`sar 2 3` ... ukazuje využití CPU, paměti, disku a virtuální paměti - 3 testy po 2 sekundách  
`top` ... využití paměti, CPU  
`vmstat 1 2` ... využití virtuální paměti, 2 testy po sekundě  
`kdump` ... při pádu jádra uloží paměť na disk  
[`perf`](https://perf.wiki.kernel.org/index.php/Tutorial) ... sledování výkonu jádra - netriviální příkaz  
[`SystemTap`](http://sourceware.org/systemtap/) ... informace o systému atd.  

```bash
gdb install_root /java/jre/bin/java PID
generate core1.PID
detach
quit
```

generování core souboru  

## Procesor

`cpuburn` (`burnP6`) - (pages.sbcglobal.net/redelm) test Intel PP, PII, PIII, Celeron. Pozor na přehřátí  
`mbmon` ... (<www.nt.phys.kyushu-u.ac.jp/shimizu/download/download.html>) monitorování teploty a napětí  
`xmbmon`  
`sensors` ... senzory napětí a teploty  
`sensors-detect` ... nahraje moduly jádra pro sledování senzorů  
`/proc/cpuinfo` ... procesor  
`/usr/share/doc/packages/sensors/prog/init/lm_sensors.init.suse start` ... inicializace  
`stress -c 3 -i 2 -m 3 --vm-bytes 128M -d 1 --hdd-noclean --hdd-bytes 3G --timeout 30s` ... (weather.ou.edu/%7Eapw/projects/stress) test procesoru, paměti i HDD zároveň, 30 sekund  

## Paměť

`vmstat` ... velikost virtuální paměti a její využití  
`free` ... velikost a využití paměti  
`/proc/meminfo` ... velikost paměti  
`pmap PID` ... ukáže informace o procesu, jaké knihovny zabírají kolik místa v paměti  
`swapon` ... ukáže swap oddíly, které se používají  
`memtest86` ... (<www.memtest86.com>)  
`memtest86+` ... (<www.memtest86.org>)  
`memtester` ... (pyropus.cz/software/memtester)  
`strings /proc/$PID/environ` ... ukáže proměnné prostředí pro běžící proces  

## Disky

`/proc/ide/ide0/hda/model` ... název modelu disku  
`/proc/ide/ide0/hda/capacity` ... počet 512bajtových bloků  
`fdisk -l` ... vylistuje disky a diskové oddíly  
`hdparm /dev/hda` ... zjistí možnosti disku (DMA atd.)  
`hdparm -c1 -d1 /dev/hda` ... zapne DMA a IO_support32  
`hddtemp /dev/hdd` ... (<www.guzu.net/linux/hddtemp.php>) monitorování teploty disku -s log  
`hddtemp -d /dev/hda; telnet localhost 7634` ... démon, přes TCP ukazuje teplotu  
`smartctl -l error /dev/hda` ... S.M.A.R.T. záznamy o chybách  
`smartctl -a /dev/hda` ... všechny informace S.M.A.R.T. (smartmontools.sourceforge.net)  
`/proc/sys/dev/cdrom/autoeject`, `autoclose`, `lock` ... vlastnosti mechaniky CD-ROM: automatické vysunutí po odmountování, automatické zasunutí při mountování, zámek při mountování  
`echo 1 > /sys/bus/scsi/drivers/sd/block/device/rescan`  

`ll /sys/bus/scsi/drivers/sd/0\:0\:1\:0/`  
`lsscsi`  
`echo "- - -" > /sys/class/scsi_host/host0/scan` ... přidání zařízení SCSI  
`lsscsi`  
`echo 1 > /sys/bus/scsi/drivers/sd/0\:0\:6\:0/delete` ... smazání zařízení SCSI  
`lsscsi`  

## Zvuková karta

`/proc/asound/cards`  
`aplay -l` ... seznam zařízení, která mohou přehrávat zvuk  
`alsamixer`  
`aplay aaa.wav`  
`aplay -D plug:surround51 chan-ad.wav` - (ftp://ling.ll.hawaii.edu/pub/greg/Surround-SDL-testfiles.tgz) test surround zvuku  

## Monitor, grafická karta, klávesnice, myš

`get-edid | parse-edid` ... (john.fremlin.de/programs/linux/read-edid) informace o monitoru, výstup textu pro xorg.conf  
`screentest` ... (<www.fi.muni.cz/~kas/screentest>) grafický test monitoru  
`xev` ... test myši a klávesnice  

## Logy, sledování událostí

`tail -f /var/log/messages`  
`dmesg` ... výpisy jádra  
`dbus-monitor --system` ... sledování událostí [D-Busu](https://www.freedesktop.org/wiki/Software/dbus/) v reálném čase – systém (Wi-Fi, síťová karta, zařízení atd.)  
`dbus-monitor --session` ... sledování session, například [screensaver](https://people.gnome.org/~mccann/gnome-screensaver/docs/gnome-screensaver.html#gs-signal-ActiveChanged)  
`/etc/dbus-1/` ... konfigurace D-Busu  
`/bin/dbus-daemon`, `dbus-launch` ... spuštění služby D-Bus - směrování událostí pro výměnu informací mezi aplikacemi  
`journalctl` ... /var/log/messages v systemd (RH 6, Fedora 20 atd.)  
`journalctl --vacuum-time=10d` ... vyčistí logy (/var/log/journal), nechá jen 10 dní logů  
`journalctl --vacuum-size=2G` ... vyčistí logy (/var/log/journal), nechá jen 2 GB  

## Nápověda, dokumentace

`export MANPATH=/usr/share/man` ... nastaví cestu k man stránkám  
`man -k disk` ... vypíše všechny man stránky, kde je v popisu obsaženo „disk“  
`nroff -man` [`manpage.1`](manpage.txt) ... zobrazí, jak bude manuálová stránka vypadat  
`groff -man -Tascii page.txt` ... zobrazí z ASCII souboru manuálovou stránku (jako nroff)  
`groff -man manpage.txt > file.ps` ... vytvoří PostScriptový soubor z manuálové stránky  
`man2html -title 'Titulek' < Ascii_soubor.txt > html_soubor.html` ... převede soubor s definicí manuálových stránek do HTML  

## Konzole - RSA

[RSA](http://en.wikipedia.org/wiki/IBM_Remote_Supervisor_Adapter)  
[OpenIPMI](http://openipmi.sourceforge.net/) ... otevřený projekt k [IPMI](http://en.wikipedia.org/wiki/Intelligent_Platform_Management_Interface)  
[IBM Advanced Settings Utility (ASU)](http://www-947.ibm.com/support/entry/portal/docdisplay?brand=5000008&lndocid=MIGR-55021) ... nástroj pro konfiguraci karet RSA na IBM xSeries
