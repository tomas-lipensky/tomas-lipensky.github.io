---
title: LINUX - X Windows
---

## Externí odkazy

[Popis xserver architektury](http://en.wikipedia.org/wiki/X_Window_System_protocols_and_architecture)  
[SysAdminGuide](https://wiki.gnome.org/SysAdminGuide) na wiki.gnome.org – návod na správu GNOME  
[SysAdminGuideUpdate](https://wiki.gnome.org/SysAdminGuideUpdate) na wiki.gnome.org  

### X Windows

[startx, xinit](http://xwinman.org/basics.php)  
`startx -- :1` ... spuštění druhého Xwindows  
`startx -- :2` ... spuštění třetího Xwindows  
`gimp --display :2` ... spuštění gimpu ve třetím Xwindows  
`/etc/X11/xdm/Xsession` ... globální nastavení správce oken  
`~/.xinitrc` ... uživatelské nastavení správce oken (spuštění správce: `exec WM`)  
`xinit /usr/bin/ck-launch-session startlxde` ... spuštění okenního správce LXDE z příkazové řádky s [ConsoleKit](http://www.freedesktop.org/wiki/Software/ConsoleKit) (s podporou HAL)  

### Konfigurace, testy konfiguračních souborů

`Xorg -configure` ... načte všechny ovladače, detekuje hardware a zapíše to do xorg.conf  
`xorgcfg -textmode` ... nastavení X-ek v textovém režimu  
`xorgconfig`, `x86config` ... nastavení X-ek  
`X -probeonly` ... spustí X-ka jen pro otestování nastavení  
`ddcprobe` ... kontrola, zda kudzu správně detekoval vlastnosti monitoru a karty  
`xev` ... otestování a vypsání událostí (X event) – vstupních zařízení, zobrazí číslo zmáčnuté klávesy atd.  
[`~/.Xdefaults`](https://wiki.archlinux.org/index.php/Xdefaults) ... nastavení pro jednotlivé aplikace  
`~/.xinitrc` ... nastavení spouštění X-ek  
[`~/.dmrc`](etc-dmrc) ... nastavení defaultního správce oken, jazyka, klávesnice  
[`/etc/X11/xorg.conf`](etc-xorg-conf) ... nastavení hardwaru (grafické karty, monitory, klávesnice, myš) pro Xka  
`synclient` [`TouchpadOff`](http://www.x.org/archive/X11R7.5/doc/man/man4/synaptics.4.html)`=1` ... zakazuje používání touchpadu za chodu (přepínač TouchpadOff v xorg.conf) a jiné nastavení touchpadu od Synapticsu  
`xinput --disable 15` ... zakáže power tlačítko  
`xinput set-prop 12 'Device Enabled' 0` ... zakáže vstupní zařízení číslo 12  
`xinput --list` ... seznam všech [xinput](http://en.wikipedia.org/wiki/DirectInput) zařízení  
`xinput set-button-map $(xinput --list | grep TouchPad | cut -c55-56) 1 2 3 5 4 7 6` ... změní směr skrolování u TouchPad zařízení  
`xrandr --current` ... aktuální konfigurace monitorů  
`xrandr --output VGA --mode 1024x768` ... nastaví mód pro monitor VGA  
`xrandr --output LVDS-0 --rotate left` ... otáčí monitor LVDS-0 doleva
`xrandr --output VGA --right-of LVDS` ... nastaví, že monitor VGA bude napravo od LVDS  
`xrandr --output LVDS-0 --set BACKLIGHT 15` ... nastaví podsvícení monitorů  
`xrandr --prop` ... ukáže nastavení monitorů  

### Správci přihlášení, spouštění X-ek

`system-switch-displaymanager` ... výběr správce přihlášení  
`/etc/X11/prefdm` ... konfigurační soubor pro start správce přihlášení  

#### [GDM](http://library.gnome.org/admin/gdm/stable/) - Gnome Desktop Manager

[`/etc/gdm/custom.conf`](http://library.gnome.org/admin/gdm/stable/configuration.html.en)  
`/usr/share/xsessions/*.desktop` ... definice správců oken  

##### [KDM](http://muzso.hu/2007/05/05/kdm-greeter-customized-session-list-and-default-session)  

##### XDM

`/etc/X11/xdm/Xsession` ... výchozí konfigurace spouštěče správců oken  
`~/.xsession` ... uživatelská konfigurace spouštěče správců oken  

##### CDM

`~/.Xdefaults`: `*wmStartupCommand: /usr/X11R6/bin/fvwm` ... vybere správce oken pro uživatele  
`~/.Xdefaults`: `*waitWmTimeout: 2`

##### LXDM

## Okenní správci (Window managers)

* [GNOME (gnome-session)](#gnome)
* KDE (startkde)
* XFCE4 (startxfce4)
* Blackbox (blackbox)
* FVWM (fvwm, fvwm2)
* Window Maker (wmaker)
* IceWM (icewm)
* [LXDE](#lxde)
* [Cinnamon](#cinnamon)

### GNOME

[GNOME](http://library.gnome.org) ... stránky projektu

[Spouštění gnome](http://www.yolinux.com/TUTORIALS/GNOME.html)  
`gconftool-2 --dump / | grep "<key>" | cut -d'>' -f2 | cut -d'<' -f1 | less` ... výpis všech klíčů nastavení gnome  
`gconftool-2 --dump / > gnome.xml` ... výpis aktuálního nastavení gnome  
`gconftool-2 --direct --config-source xml:readwrite:/etc/gconf/gconf.xml.defaults --type bool --set /schemas/apps/gnome-session/options/logout_prompt false` ... nastavení defaultní hodnoty – neptá se při odhlašování
`gconftool-2 --direct --config-source xml:readwrite:/etc/gconf/gconf.xml.mandatory --type string --set /system/http_proxy/host wwwproxy.xyz.com` ... nastaví proxy, kterou uživatel nemůže změnit  
`gconftool-2 --direct --config-source xml:readwrite:/etc/gconf/gconf.xml.defaults --type int --set /apps/metacity/general/num_workspaces 4` ... nastaví počet ploch  
`gconftool-2 --direct --config-source xml:readwrite:/etc/gconf/gconf.xml.mandatory --type string --set /apps/metacity/global_keybindings/panel_run_dialog '<Alt>F3'` ... nastavení klávesových zkratek  
`gconftool-2 --direct --config-source user-configuration-source --recursive-unset` ... reset uživatelských hodnot na defaultní  
`gsettings set org.gnome.shell.extensions.dash-to-dock show-apps-button false` ... vypne tlačítko Aplikace v doku  
`gsettings set org.gnome.settings-daemon.plugins.media-keys screenshot '[]'` ... odregistruje PrtScreen tlačítko od screenshotu  
`/usr/lib/bonobo/servers/*.servers` ... aplety  
`/usr/share/themes/*/index.theme`  
`~/.local/share/mime:/usr/local/share/mime:/usr/share/mime` ... definice provázanosti koncovek souborů a protokolů s programy (MIME)  
`update-mime-database ~/.local/share/mime` ... update provedených změn  
`gnomevfs-info soubor` ... vypíše informace o souboru a detekovaný MIME typ  
`gnome-session` ... správce seance – iniciuje gnome  
`gnome-shell --version` ... verze gnomu  
`gnome-settings-daemon` ... konfiguruje vzhled a parametry gnome  
`gnome-panel` ... panely  
`metacity` ... window manager  
`pkg-config --variable=privlibexecdir gnome-screensaver` ... zjistí, kde sídlí gnome-screensaver  
`pkg-config --variable=themesdir gnome-screensaver` ... zjistí, kde jsou uloženy spořiče obrazovky  
`Brasero` + `gstreamer-plugins-ugly` ... vypaluje i MP3 na CD  

Shell extensions:
`journalctl /usr/bin/gnome-shell` ... logy shell rozšíření  
`alt-F2` -> `lg` ... Looking glass  
[sound-output-device-chooser](https://extensions.gnome.org/extension/906/sound-output-device-chooser/)  
Clipboard Indicator  
Desktop Icons  
Draw On You Screen  
PulseAudio Loopback Device  
Remove App Menu  
Suspend  
system-monitor  
Ubuntu Dock  
Ubuntu AppIndicators  

### LXDE

používá Freedesktop.org standardy, konfigurace lze dělat i pomocí xdg-utils  
[Spuštění LXDE](https://wiki.archlinux.org/index.php/LXDE_%28%C4%8Cesky%29) po startu  
[FAQ](http://wiki.lxde.org/en/LXDE:Questions) k LXDE – konfigurace ldxe.rc.xml atd  
[~/.config/openbox/lxde-rc.xml](http://en.gentoo-wiki.com/wiki/Openbox#Create_custom_keyboard_shortcuts) – popis konfiguračního souboru  
`gpicview` ... prohlížeč obrázků  
`lxappearance` ... nastavení vzhledu LXDE  
`lxlauncher` ... otevře na ploše interaktivní spouštěč aplikace (něco jako menu)  
`lxmusic` ... přehrávač hudby  
`lxpanel` ... správce panelů a menu, je standardně spouštěn při startu lxde  
`lxpanelctl config` ... konfigurace panelů  
`lxrandr` ... mění rozlišení obrazovky a dalších monitorů, ukazuje jednotlivá rozlišení – součást LXDE  
`lxsession` ... správce sezení – spouští autostart procesy, nastavení plochy atd.  
`lxsession-edit` ... povolení/zakázání programů v autostartu  
`lxshortcut -o a.desktop` ... vytvoří spouštěč a.desktop  
`lxshortcut -i pidgin.desktop -o a.desktop` ... ze spouštěče pidgin.desktop udělá spouštěč a.desktop  
`lxtask` ... okno seznamu aplikací, cpu využití, paměť atd. – něco jako top  
`lxterminal` ... terminál  
`openbox --reconfigure` ... načte konfiguraci lxde-rc.xml a změní parametry běžícího Openboxu  
`pcmanfm` ... správce souborů  
`startlxde` ... spouštění LXDE, tento proces spustí další procesy jako lxsession atd  
`su - -c nm-applet` ... applet NetworkManager (v liště)  
`xarchiver` ... správce archivu  
`~/.config/lx*` ... osobní nastavení  
`/usr/share/lx*/profile/` ... globální nastavení  
`xrandr --output VGA1 --left-of LVDS1` ... nastaví, že druhý monitor bude nalevo od prvního (možno použít left-of, above, below)  
`xrandr --output LVDS1 --mode 1440x900` ... změní rozlišení obrazovky  
`xrandr --output VGA1 --same-as LVDS1` ... nastaví, že oba monitory ukazují totéž  
`xrandr --output VGA1 --off` ... vypne zobrazování na VGA1  

### Cinnamon

`cinnamon --replace` ... restart Cinnamonu  
`cinnamon-settings panel` ... konfigurační panel  
`cinnamon-settings applets`  
`cinnamon-settings extensions`  
`gsettings set org.cinnamon.desktop.wm.preferences num-workspaces 4` ... počet pracovních ploch  
`gsettings set org.nemo.desktop show-desktop-icons false` ... skrytí ikon z plochy  
`gsettings set org.cinnamon.desktop.wm.preferences resize-with-right-button true` ... změna velikosti okna pravým tlačítkem  
`dconf dump /org/cinnamon/desktop/keybindings/ > keybindings-backup.dconf` ... export klávesových zkratek  
`dconf load /org/cinnamon/desktop/keybindings/ < keybindings-backup.dconf` ... import klávesových zkratek  
`gsettings set org.gnome.gnome-screenshot auto-save-directory file:///home/USER/some_path` ... adresář pro screenshoty  
`/etc/xdg/autostart/nm-applet.desktop` ... globální profil appletu  
`~/.config/autostart/nm-applet.desktop` ... lokální profil appletu  

### Nastavení klávesnice

[`xmodmap`](http://wiki.eeeuser.com/howto:moveshiftkey) ... změna klávesnicové mapy a tlačítek myši pod X  
`xmodmap -e "remove shift = Shift_L"` ... zruší funkci levého shiftu  
`xmodmap -e "add shift = Shift_L"` ... zapne funkci levého shiftu  
`xmodmap -e "keycode 111 = Down"` ... tlačítko nahoru bude dělat akci „dolu"  
`xmodmap -e "remove lock = Caps_Lock"` ... vypne funkci CapsLock  
`setxkbmap cz` ... nastaví českou klávesnici pod X (resp. us anglickou, ...)  

### Nastavení plochy, šetření energie atd.

`xsetroot` ... mění nastavení prvního (root) okna  
`xsetroot -solid navy` ... nastaví barvu pozadí  
`xset +dpms` ... zapne šetření energie dpms pro X-ka  
`xset dpms force standby` ... standby mód ihned  
`xset dpms force off` ... ihned vypne  
`xset s activate` ... aktivuje spořič  
`xscreensaver -no-splash &` ... zapne démona, který automaticky zapne spořič obrazovky  
`xscreensaver-command -activate` ... aktivuje spořič v xscreensaver démonu  
`xdg-screensaver lock` ... aktivuje spořič + zamkne obrazovku na heslo  
`gnome-screensaver-command -l` ... zamkne obrazovku v Gnome  

### Sdílení a připojení k X-windows

`xhost - bart` ... zakáže přihlašování do X z barta  
`xhost + 1.2.3.4` ... povolí sdílení těchto Xek z adresy 1.2.3.4  
`xhost -` úplně zakáže sdílení těchto X-ek  
`xauth list` ... ukáže seznam certifikátů Magic-cookie  
`/etc/X11/xdm/kdmrc` -> `"-listen tcp"` + otevřít porty 6000-6010 na firewallu  

### vnc server

`service vncserver start/stop/status`  
`/etc/sysconfig/vncservers`  
`$HOME/.vnc/xstartup`  
`vncserver`  
`vncpasswd`  

### vnc klient

`vncviewer host:screen`  
`vncviewer -via user@host localhost:1` ... přes ssh  

### NX

[NX](http://en.wikipedia.org/wiki/NX_technology) ... vylepšení X-server komunikace přes síť (SSH komunikace atd)  

##### Přeposlání X packetů přes ssh

`ssh -X aaa` ... povolení přeposílání X paketů při spojení na server aaa
`ssh -Y aaa` ... povolení přeposlání ověřených X packetů při spojení na server aaa  
`ssh -R 6000:localhost:6000 aaa` ... spojení na server aaa a vytvoření tunelu pro port 6000 (porty pro přenos X packetů 6000-6009)  
`export DISPLAY="localhost:0.0"` ... nastavení, že X packety půjdou portem 6000 (:1.0 pro 6001, ...)  
`xauth list`  

#### Ostatní příkazy

`rexec` ... tcp/ip příkaz posílající příkaz vzdálenému systému k provedení  
`import -window root obrázek.png` ... screenshot  
`xclock -d -update 1 -geometry +819+710 &` ... hodiny  
`startx -- :1` ... pustí další X server (může běžet na každé konzoli) s default windows správcem  
`xinit` ... pustí X server bez windows správce  
`Shift-PgUp/PgDown`  

### Menu, MIME typy a výchozí aplikace podle Freedesktop.org standardu

`~/.config/` ... osobní nastavení, soubory dané standardem [freedesktop.org](http://www.freedesktop.org/wiki/)  
[xdg-*](http://portland.freedesktop.org/xdg-utils-1.0/) ... utility z xdg-utils pro konfiguraci [freedesktop.org](http://en.wikipedia.org/wiki/Freedesktop.org) věcí  
[xdg-mime](http://portland.freedesktop.org/xdg-utils-1.0/xdg-mime.html) ... práce s MIME, instalace nových, asociace aplikací  
`xdg-mime query filetype /tmp/obr.jpg` ... zjistí, jaký mime typ odpovídá tomuto souboru  
`xdg-mime query default image/png` ... zjistí, jaká aplikace otevře tento MIME  
`xdg-mime default totem.desktop video/mp4` ... nastaví výchozí aplikaci pro MIME video/mp4  
`alacarte` – editor menu  
`/etc/xdg/menus/*.menu` ... definice složek v nabídce hlavního menu  
`/usr/share/applications/*.desktop` ... definice položek v menu  
`/usr/share/applications/defaults.list` ... definice výchozích aplikací pro jednotlivé MIME typy  
`/usr/share/applications/mimeinfo.cache` ... všechny registrované aplikace pro jednotlivé MIME typy  
`/usr/share/mime/globs` ... globální nastavení koncovek souborů a jejich MIME typu  
`/usr/share/desktop-directories/*.directory` ... definice názvů složek a ikon v hlavním menu  
`$HOME/.local/share/mime/globs` ... definice koncovek souborů a názvy MIME typu  
`$HOME/.local/share/applications/mimeapps.list` ... lokální nastavení pro uživatele  
`$HOME/.local/share/applications/defaults.list` ... lokální nastavení pro uživatele  

### Fonty

X Core fonts ... první, nevyhlazené fonty, jsou v `xorg.conf`, načítá je Xfs  
Xft ... definuje se v `/etc/fonts`, `~/fonts/`, pro GTK, Qt  
`fonts.dir`, `fonts.scale` ... seznam fontů v adresáři, seznam škálovatelných fontů.  
. vygeneruje se mkfontdir, mkfontscale. Nejdříve spustit mkfontscale. Pak lze přidat do xorg.conf, nebo xfs  
cp *.ttf cd /usr/X11R6/lib/X11/fonts/TTF  
ttmkfdir > fonts.scale  
mkfontdir  
`xfontsel` ... přehled x fontů včetně jejich ukázky  
`/etc/fonts/fonts.conf` ... konfigurace fontů  
[fontconfig](http://freedesktop.org/software/fontconfig) ... nástroj na konfiguraci fontů  
`fc-list` ... seznam fontů, co jsou k dispozici  
`fc-cat` ... informace o fontech v cache  
`fc-cache /usr/share/X11/fonts/Type1` ... vytvoří cache fontů  
`fc-scan /usr/share/X11/fonts/Type1` ... prozkoumá adresář a najde fonty  

### Oblíbené programy

`xnview` ... prohlížeč obrázků (xorg-x11-fonts-100dpi xorg-x11-fonts-75dpi xorg-x11-fonts-misc xorg-x11-fonts-ISO8859-1-100dpi xorg-x11-fonts-ISO8859-1-75dpi)  
`recordmydesktop --on-the-fly-encoding --fps 6 --buffer-size 5000 -o a.ogv` ... nahrávání plochy i se zvukem  
`cheese` ... nahrávání z kamery  

### Ovládání oken, clipboardu atd

`xwininfo` ... napíše informace o oknu, které se vybere (rozměry, id, poloha atd.)  
`xwininfo -root -children -int` ... seznam všech oken, id (jako integer), rozměry, poloha  
`xwininfo -name "Queue Checker"` ... id okna s tímto popisem  
`xprop -id 0x6e00faa` ... napíše informace o okně id 0x6e00faa = PID atd.  
`xprop -id $(xprop -root 32x '\t$0' _NET_ACTIVE_WINDOW | cut -f 2) _NET_WM_NAME` ... napíše jméno aktivního okna

`xdotool getactivewindow` ... ukáže id aktivního okna  
`xdotool getwindowpid 212132` ... ukáže číslo pidu, co vlastní to okno  
`xdotool getwindowgeometry 3124213` ... ukáže geometrii okna id 3124213  
`xdotool search --name "Queue checker"` ... ukáže id okna se jménem queue checker  
`xdotool search --pid 1234` ... ukáže id oken, které vlastní proces 1234  
`xdotool getmouselocation --shell` ... ukáže lokaci myši  
`xdotool windowkill 12233` ... zabije okno id 12233  
`xdotool click 1` ... klikne tlačítkem 1 (levým)  
`xdotool mousemove 70 100` ... přesune myš na pozici  
`import a.png` ... (ImageMagick) screenshot  
`xclip -selection c -o` ... vypíše clipboard (ctrl-v)  
`xclip -o` ... vypíše, co je označeno  
`echo test | xclip -selection c` ... vloží do schránky (ctrl-c)  
`xsel` ... vypíše co je označeno kurzorem (jako xclip -o)  
`qdbus org.gnome.ScreenSaver /ScreenSaver org.gnome.ScreenSaver.GetActive` ... napíše, zda je gnome screensaver aktivní  
`qdbus org.kde.screensaver /ScreenSaver org.freedesktop.ScreenSaver.GetActive` ... napíše, zda je kde screensaver aktivní  

#### xorg-x11-apps

[`xwd`](https://en.wikipedia.org/wiki/Xwd) ... snímání obrazovky, ukládá do formátu xwd (X Window Dump)  
`sleep 3 ; xwd -root | xwdtopnm | pnmtopng > Screenshot.png` ... za 3 sekundy sejme celou obrazovku  
`convert xwdss.xwd xwdss.png` ... (ImageMagick) převod xwd do png  
`xwud` ... prohlížení xwd souborů. Další programy, co to podporují, jsou gimp, xnview, xv, ImageMagick, Netpbm, ...  
`/usr/bin/identify a.png` ... (ImageMagick) identifikuje soubor, ukáže rozměry atd.  
`/usr/bin/display a.png` ... (ImageMagick) zobrazí obrázek, umožňuje editaci (crop, zvýraznění)  
`gnome-screenshot` ... screenshot od gnoma  

#### xautomatizace

`visgrep` ... vizuální grep, najde obrázek na ploše a vrátí jeho polohu  
`patextract` ... vyextrahuje vzor z png obrázku, lze pak použít s visgrepem  
`xte` ... strojové ovládání myši, klávesnice, clipboardu  

### Programy a užitečné nástroje

`/usr/bin/flameshot gui` ... Flameshot – sejme část obrazovky, umí do snímku kreslit
