---
title: OpenWRT
---

## Typy routerů a firmware

### WRT54GL

- Stáhnout a nahrát image [Kamikaze](http://downloads.openwrrt.org/kamikaze/8.09.2/brcm-2.4): openwrt-54h-squashfs.bin (jádro 2.4, umožňuje měnit parametry NVRAM)
- Připojit se k routeru: telnet 192.168.1.1
- nvram set boot_wait=on
- nvram set boot_time=10
- nvram commit &amp;&amp; reboot
- Stáhnout a nahrát image [Backfire](http://downloads.openwrrt.org/backfire/10.03/brcm47xx): openwrt-54h-squashfs.bin (jádro 2.6)
- Resetovat router, například odpojením napájení, a počkat 5 sekund
- Nabídnout image ke stažení přes TFTP: tftp -i 192.168.1.1 PUT openwrt-54h-squashfs.bin
- Připojit se k routeru: telnet 192.168.1.1
