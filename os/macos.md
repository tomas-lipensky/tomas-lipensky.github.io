---
title: macos
---

## GUI

### Finder

`defaults write com.apple.finder _FXShowPosixPathInTitle -bool YES` ... nastaví, že Finder ukazuje plnou cestu pro aktuální zobrazení  
`Shift-Command-G` ... dialog na zadání cesty, kam se přemístit  

## Služby

`launchctl list` ... seznam služeb  
`launchctl unload /System/Library/LaunchDaemons/ssh.plist` ... zastavení/stop služby  

## Uživatelé

`dscl . -list /` ... seznam všech spravovaných objektů pomocí dscl  
`dscl . -list /Groups` ... seznam uživatelských skupin  
`dscl . -read /Users/uzivatel` ... informace o uživateli uzivatel  
`sudo dscl . -passwd /Users/uzivatel heslo` ... nastavení hesla  
`dscl . -delete /Users/uzivatel` ... smaže uživatele  

## Balíčkovací systém

`sudo installer -verbose -pkg aaa.pkg` ... nainstaluje balíček  
`pkgutil --pkgs` ... seznam nainstalovaných balíčků  
`pkgutil --pkg-info net.pulsesecure.TnccPlugin.pkg` ... informace o balíčku  
`pkgutil --only-files --files net.pulsesecure.TnccPlugin.pkg` ... seznam nainstalovaných souborů z balíčku  

### Homebrew

`brew install corkscrew`       # ==> tunnel SSH through HTTP proxies  
`brew install htop`            # ==> <https://htop.dev>  
`brew install node`            # ==> <https://nodejs.org>  
`brew install tree`            # ==> <http://mama.indstate.edu/users/ice/tree>  
`brew install vim`             # ==> <https://www.vim.org>  
`brew install -vd Azure/kubelogin/kubelogin`   # nainstaluje kubelogin, -v verbose, -d debug  
`brew install --cask balíček` ... některé balíčky jsou typu cask - instalace balíčku  
`brew uninstall --cask balíček` ... odinstalace cask balíčku  
`brew upgrade --cask --greedy --all` ... upgrade a přeinstalování všech cask balíčků  
`brew --repository` ... ukáže adresář Brew  
`brew doctor` ... hledá problémy v Brew  

### Macports

`port` ... management [balíčků](https://ports.macports.org/search)  
`sudo port -v selfupdate`  
`sudo port install nodejs10` ... instalace node  
`port installed` ... seznam nainstalovaných balíčků  

### pkgsrc

## Síť/network

[https://github.com/xjasonlyu/tun2socks/wiki/Examples](https://github.com/xjasonlyu/tun2socks/wiki/Examples) ... Socks5 nastavení  
**Síťové karty**  
`ifconfig` ... seznam síťových zařízení a IP adres  
`ifconfig lo0 10.0.0.1 alias` ... přidá další alias (IP adresu)  
`scutil --proxy` ... ukáže nastavení proxy  

**Routing**  
`netstat -rn` ... zobrazí routovací tabulku  
`route delete default`  
`route add default 192.168.0.1`  
`route change default -interface $INTF`  
`route change 192.168.0.0/16 -interface $INTF`  
`route -n add -net 192.168.2.0/24 192.168.1.1`  
`networksetup -listallnetworkservices` ... nastavení sítě, které přetrvá restart  
`networksetup -listnetworkserviceorder` ... jiné vylistování  
`networksetup -setadditionalroutes networkservice [dest1 mask1 gate1] [dest2 mask2 gate2]` ... další trasy ve tvaru [destN maskN gateN]  
`networksetup -setdnsservers Wi-Fi empty` ... vyčistí nastavení pro jmenný překlad pro Wi-Fi  

**firewall - pf packet filtering**  
`pfctl -d` ... zakáže packet filtering (firewall)  
`pfctl -e` ... povolí firewall  
`pfctl -F all` ... Flush - smaže všechna pravidla (rules, nat, queue, info)  
`pfctl -z` ... smaže statistiky  
`pfctl -s all` ... ukáže všechna pravidla  
`pfctl -v -s rules` ... ukáže pravidla RULES i se statistikami  
`pfctl -vvsTables` ... seznam tabulek  
`echo "rdr pass on lo0 inet proto tcp from any to 10.0.0.1 port 80 -> 127.0.0.1 port 3000" | sudo pfctl -ef -` ... přesměrování portu 80 na 127.0.0.1:3000  
`pfctl -v -n -f /etc/pf.conf` ... otestování síťových pravidel  
`pfctl -v /etc/pf.conf` ... načtení síťových pravidel  
`pfctl -q` ... tichý mód  

**name resolution**  
`discoveryutil udnsflushcaches` ... vyprázdní cache DNS (starší macOS)  
`dscacheutil -flushcache` ... vyprázdní cache DNS  

**Síťové profily**  
`networksetup -listlocations` ... seznam profilů, tzv. lokací  
`networksetup -getcurrentlocation` ... ukáže aktuální profil  
`networksetup -switchtolocation aaa` ... přepne na profil aaa  

## Správa zařízení a disků

`system_profiler SPUSBDataType` ... ukáže připojená USB zařízení  
`system_profiler SPPCIDataType` ... seznam PCI zařízení  
`system_profiler -detailLevel mini` ... informace o systému - hardware, software, network  
`diskutil list` ... seznam disků  
`diskutil listFilesystems` ... seznam file systémů  
`ioreg -p IOUSB` ... seznam USB  

## other

### zsh

`for i in ${(f)services}; do echo a:$i; done` ... rozloží mnohařádkový text na pole jednořádkových a projede smyčkou for  

`csrutil status` ... stav System Integrity Protection  

`xattr -dr com.apple.quarantine /usr/local/bin/saml2aws` ... povolí spouštění binárky  

## Aplikace

`open -a "Microsoft Edge" https://tomas-lipensky.github.io` ... otevře URL v Microsoft Edge  

### Microsoft Defender

`mdatp`  

### Java Virtual Machine

`/usr/libexec/java_home` ... ukáže cestu k výchozí javě  
`export JAVA_HOME=$(/usr/libexec/java_home -v 21)` ... nastaví výchozí javu na verzi 21
