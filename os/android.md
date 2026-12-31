---
title: android
---

## Externí odkazy

[www.linuxreaders.com/category/android](http://www.linuxreaders.com/category/android)  

## IDE, utility, propojení Androidu a PC

[Android Studio](https://developer.android.com/studio/index.html)  
[Jak nastavit prostředí (v tutoriálu MobileFirst)](https://mobilefirstplatform.ibmcloud.com/tutorials/en/foundation/7.1/setting-up-your-development-environment/setting-up-the-android-development-environment/)

## Odkazy na aplikace

[www.freewarelovers.com/android](http://www.freewarelovers.com/android)  
[market.android.com](http://market.android.com/)  

## Služby Google

`https://www.google.com/android/devicemanager` ... Device Manager najde telefon, zablokuje ho atd.  
`https://www.google.com/landing/now` ... chytrá upozornění podle času, místa atd.  

## Oblíbené aplikace

Barnacle Wifi Tether  
Advanced Task Killer  
APG  
DroidWall  
[STDroid](https://w3.tap.ibm.com/tap/app/2126)  
[Android WiFi LEAP Configuration Manager](https://w3.tap.ibm.com/tap/app/1689)  
AirDroid ... připojení k Androidu z PC a následné ovládání  

## Příkazy v terminálu

`netcfg` ... seznam síťových karet  

## Připojení LG GT540 k počítači - Linux

[Návod, jak nainstalovat SDK a vytvořit testovací aplikaci](http://www.if-not-true-then-false.com/2010/android-sdk-and-eclipse-adt-on-fedora-centos-red-hat-rhel/)  

- Stáhnout: [Android SDK](http://developer.android.com/sdk/index.html) + [fastboot](http://developer.htc.com/adp.html)
- Na telefonu:
  - vypnout Nastavení - SD karta - „USB Mass Storage“
  - zapnout Nastavení - Aplikace - Vývoj - Ladění USB
- Rozbalit Android SDK třeba do `/usr/local/`, spustit `/usr/local/android-sdk*/tools/android` a nainstalovat nástroj Android SDK – adb (v `$SDK/platform-tools`)
- rozbalit fastboot do `/usr/local/android-sdk*/tools`
- nastavit udev, aby k zařízení mohli přistupovat i jiní uživatelé než root:

```sh
echo 'SUBSYSTEM=="usb", ATTRS{idVendor}=="1004", ATTRS{idProduct}=="618e", MODE="0666"
SUBSYSTEM=="usb", SYSFS{idVendor}=="1004", MODE="0666"' > /etc/udev/rules.d/51-android.rules
```

- připojit LG pomocí USB
- otestovat připojení: `lsusb; dmesg | tail -10`

### [adb](http://android-dls.com/wiki/index.php?title=ADB) - Android Debug Bridge

`adb devices` ... seznam připojených zařízení (musí být zapnuté ladění USB na telefonu)  
`adb shell` ... získá interaktivní shell z telefonu  
`adb push` ... přenese soubor do Androidu  
`adb pull` ... přenese soubor z Androidu  
`adb reboot`  
`adb shell`  
`adb` [`logcat`](http://www.androidcentral.com/android-201-10-basic-terminal-commands-you-should-know) ... vypíše různé logy Androidu  

### fastboot

Po nabootování telefonu do fastbootu, speciálního režimu, který umožňuje například modifikaci spouštěcí sekvence, se ve fastbootu pracuje pomocí příkazu [fastboot](http://android-jotting.blogspot.com/2010/11/how-to-use-fastboot-on-ubuntu.html). Režim fastboot je umožněn jen v některých ROM.  

## Vývoj aplikací pro Android v Android SDK

[Hello World.apk](http://blog.firszt.eu/index.php?post/2011/02/09/Hello-World%2C-my-first-android-application-in-3-staeps-%28CLI-only%29)  

## Struktura souborů

`/sdcard/Android/data/` ... data aplikací  
`/sdcard/Android/data/com.google.apps.docs>files>pinned_docs_files_do_not_edit` ... zrcadlené soubory Google Drive  

## Příkazy

[https://github.com/jackpal/Android-Terminal-Emulator/wiki/Android-Shell-Command-Reference](https://github.com/jackpal/Android-Terminal-Emulator/wiki/Android-Shell-Command-Reference)
