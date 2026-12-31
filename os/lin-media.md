---
title: lin-media
---

## Skener

`xsane` ... skenování ze skeneru, videa atd. - využívá [SANE](http://www.sane-project.org) (Scanner Access Now Easy)  
`sane-find-scanner` ... najde USB skenery  
`scanimage -d 'smfp:usb;04e8;3469;ZF5RB8KG1F00KNZ' --page-format A4 --resolution=300 --format=tiff -b` ... naskenuje obrázek do tiffu  
`xsane 'smfp:net;10.0.0.15'` ... grafické skenování, síťové spojení se Samsung M2070  
`convert out1.tif -resize 50% prihlaska2.png` ... zkonvertuje a zmenší obrázek  
`convert *png prihlaska.pdf` ... vytvoří pdf  

## Multimédia

[Inspirace jak stahovat multimédia](http://blog.root.cz/nekolikero-postrehu-z-pc-sveta/jak-stahnout-multimedialni-obsah-z-internetu/)  
`/proc/asound/cards`  
`alsamixer` ... zesílování, zeslabování zvuku  
`aplay aaa.wav` ... přehraje aaa.wav  
`aplay -L` ... vylistuje všechny PCM  
`aplay -l` ... vylistuje všechna zařízení, která mohou vydávat zvuk  
`aplay -vv -D front:CARD=Intel,DEV=0 /usr/share/sounds/ekiga/ring.wav`  
`aplay -D plug:surround51 chan-ad.wav` ... test surround zvuku (soubory z ftp://ling.ll.hawaii.edu/pub/greg/Surround-SDL-testfiles.tgz)  
`arecord -l` ... seznam zařízení na pořizování zvuku (input zařízení)  
`arecord -f cd - | aplay -` ... přeposlání mikrofonu na výstup  
`arecord -f cd - | tee output.wav | aplay -` ... přeposlání mikrofonu na výstup, zároveň nahrávání  
`ffmpeg -f alsa -i hw:0,0 -t 30 out.wav` ... záznam zvuku ze zařízení 0,0 (z arecord -l) po dobu 30 sekund do wav souboru  
[`ffmpeg`](https://trac.ffmpeg.org/wiki/Capture/ALSA) `-f alsa -ac 1 -ar 44100 -i default:CARD=U0x46d0x809 -t 30 out.wav` ... záznam ze zařízení (z arecord -L - ID zařízení nezávisle na restartu), kanál 1, rate 44100 Hz  
`modprobe snd-aloop pcm_substreams=1` ... nahrání modulu na nahrávání zvuku z aplikace (loopback zařízení), vyžaduje úpravu /etc/asound.conf  
`ffmpeg -f alsa -ac 2 -ar 44100 -i hw:Loopback,1,0 out.wav` ... záznam z loopback zařízení (z aplikace)  
`lsmod | grep snd`  
`lame input_file.wav output_file.mp3` ... převede wav do mp3  
`lame input.wav -b 256 --tt "song title" --ta "artist" output.mp3` ... převede do mp3 v kvalitě 256 kbps a nastaví ID tagy  
[`mplayer`](http://linux.tosovsky.info/exec.php/show=mplayer2) `-cdrom-device /dev/sr0 -cache 4096 -ao alsa:noblock:device=hw=0 cdda://.`  
`play a.wav` ... přehraje soubor wav  
`record a.wav` ... nahrává z mikrofonu do a.wav  
`pulseaudio` - nutno dát pozor na práva /dev/snd/control  
`pulseaudio --log-target=syslog --system -D --disallow-exit` ... restart démona  
`paman` ... Pulse Audio Manager  
`pavucontrol` ... ovládací panel pro PulseAudio  
`pactl load-module module-loopback latency_msec=1` ... (vyžaduje balíček pavucontrol) aktivuje posílání vstupu mikrofonu přímo do výstupu  
`pactl unload-module module-loopback` ... deaktivuje přeposlání mikrofonu na výstup  
`pavumeter` ... měří výkon reproduktorů  
`parec` ... nahrávání zvuku  
`pacmd list-modules` ... provedení PulseAudio příkazu: ukáže moduly  
`pacmd help` ... seznam příkazů  
`sox infile.aiff -r 44100 -b 16 -c 2 outfile.wav` ... převede aiff do wav  

## Video

[`/etc/mplayer/mplayer.conf`](http://how-to.wikia.com/wiki/How_to_configure_MPlayer)  
`mplayer mms://63.251.167.32/theriversidechurch` ... přehrávání streamovaného videa  
`mplayer -ao pcm -aofile output.wav infile.wma` ... konverze wma -> wav  
`mplayer /usr/share/sounds/purple/receive.wav -volume 100 -softvol -softvol-max 1000 -ao pcm:file=a.wav` ... zaslání zvuku a uložení audia do souboru  
`mplayer dvd://5 -dvd-device . -vf cropdetect` ... detekce oříznutí obrazu pro zkopírované DVD do současného adresáře  
[`mencoder`](http://man.cx/mencoder(1)/cs) `dvd://5 -chapter 2-2` ... překódování hudby/videa  
`mencoder -ovc xvid -oac mp3lame -xvidencopts fixed_quant=5 -lameopts cbr:br=128:aq=1 -aid 128 -vf crop=672:560:20:8 -chapter 7-7 -o output.avi dvd://5` ... konverze 7. kapitoly DVD do avi-xvid + mp3 zvuk  
`mencoder dvd://5 -vf crop=672:560:20:8 -ovc xvid -xvidencopts bvhq=1:chroma_opt:quant_type=mpeg:bitrate=658:pass=1 -aid 128 -oac copy -o /dev/null -chapter 5-5` ... zápis toku dat pro 2krokové kódování  
`mencoder dvd://5 -vf crop=672:560:20:8 -ovc xvid -xvidencopts bvhq=1:chroma_opt:quant_type=mpeg:bitrate=658:pass=2 -aid 128 -oac mp3lame -lameopts br=128:cbr:vol=0 -chapter 5-5 -o VIDEO.avi` ... 2. krok - překódování 5. kapitoly DVD do mpeg xvid avi souboru  
`tcprobe -i jmeno_filmu.avi` ... zjistí, jakým kodekem byl film zakódován (balíček transcode)  
`ogle` ... DVD přehrávač  
`ffmpeg -init_hw_device list` ... seznam všech hardware zařízení, která podporuje toto ffmpeg  
`ffmpeg -hwaccels` ... seznam akceleračních zařízení  
`ffmpeg -sample_fmts` ... seznam samplovacích formátů  
`ffmpeg -bsfs` ... seznam bitstreamových filtrů  
`ffmpeg -codecs` ... seznam kodeků  
`ffmpeg -formats` ... seznam formátů  
`ffmpeg -filters` ... seznam filtrů  
`ffmpeg -protocols` ... seznam podporovaných protokolů  
`ffmpeg -devices` ... seznam podporovaných zařízení  
`ffmpeg -sources v4l2` ... seznam zdrojových zařízení pro v4l2 zařízení (z -devices)  
`ffmpeg -f v4l2 -list_formats all -i /dev/video0` ... seznam podporovaných formátů pro dané zařízení  
[`ffmpeg`](https://ffmpeg.org/ffmpeg.html) `-video_size 1024x768 -framerate 25 -f x11grab -i :0.0+100,200 output.mp4` ... zaznamenání obrazovky do video souboru  
`ffmpeg -video_size 1024x768 -framerate 25 -f x11grab -i :0.0+100,200 -f alsa -ac 2 -i hw:0 output.mkv` ... zaznamenání obrazovky i se zvukem (alsa driver)  
`ffmpeg -video_size 1024x768 -framerate 25 -f x11grab -i :0.0+100,200 -f pulse -ac 2 -i default output.mkv` ... zaznamenání obrazovky se zvukem (pulse driver)  
`ffmpeg -video_size 1920x1080 -framerate 30 -f x11grab -i :0.0 -c:v libx264 -crf 0 -preset ultrafast output.mkv` ... bezeztrátové kódování (žádná komprese, velký soubor)  
`ffmpeg -i output.mkv -c:v libx264 -crf 0 -preset veryslow output-smaller.mkv` ... překódování na menší výstup (pomalu)  
[http://4youngpadawans.com/stream-camera-video-and-audio-with-ffmpeg/](http://4youngpadawans.com/stream-camera-video-and-audio-with-ffmpeg/) ... streamování a sledování videa  
[https://wiki.archlinux.org/index.php/FFmpeg#Recording_webcam](https://wiki.archlinux.org/index.php/FFmpeg#Recording_webcam) ... hodně použití ffmpeg  

### Streamování

`sudo apt install libnginx-mod-rtmp`  

na konec `/etc/nginx/nginx.conf` přidat:

```conf
rtmp {
    server {
            listen 1935;
            chunk_size 4096;
            application live
    {
        live on;
                    record off;
        hls on;
        hls_path /tmp/hls;
        hls_fragment 12s;
    }
    }
}
```

`ffmpeg -f v4l2 -framerate 10 -i /dev/video0 -c:v libx264 -crf 0 -preset ultrafast -b:v 128k -an -threads 0 -tune zerolatency -s 1028x768 -r 10 -f flv rtmp://10.0.0.4/live/test` ... streamování kamery  
`ffmpeg -s 1680x1050 -r 10 -f x11grab -i :0.0 -c:v libx264 -crf 0 -preset ultrafast -b:v 128k -an -threads 0 -tune zerolatency -s 1028x768 -r 10 -f flv rtmp://10.0.0.4/live/test` ... streamování obrazovky  
`rtmp://10.0.0.4/live/test` ... odkaz z prohlížeče, otevře se přehrávačem  

```conf
rtmp {
    server {
        listen 1935;
        chunk_size 8192;
        application vod {
            play /usr/local/nginx/rtmp;
        }
    }
}
```

a nahraje se do `/usr/local/nginx/rtmp` mp4 soubory. Přehrává se pak pomocí URL: `rtmp://10.0.0.4/vod/file_example_MP4_640_3MG.mp4` pro video file_example_MP4_640_3MG.mp4

## Kamera

`v4l2-ctl --list-devices` ... seznam zařízení asociovaných s kamerou  
`v4l2-ctl -L` ... zobrazí nastavení obrazu kamery  
`v4l2-ctl -c brightness=0` ... změna nastavení jasu  
`ffmpeg -f v4l2 -list_formats all -i /dev/video0` ... podporované formáty pro zařízení kamery  
`ffmpeg -f v4l2 -framerate 25 -video_size 640x480 -i /dev/video0 output.mkv` ... záznam z kamery do souboru  
[`fakecam`](https://snapcraft.io/fakecam) ... virtuální kamera, kde se dá měnit pozadí  

## CD

`cdda2wav -JD /dev/cdrom` ... vylistuje stopy z CD  
`cdda2wav -D /dev/cdrom -B` ... převede stopy z CD na disk  
`cdda2wav -D /dev/cdrom -t 2 file.wav` ... převede 2. stopu do souboru  
`cdrdao copy` ... zkopíruje audio CD na jiné CD  
`cdrdao read-cd --driver generic-mmc audiocd.toc` ... cdrdao copy třemi kroky - zkopíruje na disk  
`cdrdao read-cddb --driver generic-mmc audiocd.toc` ... ověří s CDDB  
`cdrdao write --driver generic-mmc audiocd.toc` ... zapíše na CDR  
`cdplay` ... přehrávání CD  

## Zvuk

`Mixxx` ... nástroj pro mixování, DJ, vysílání rádia atd.  
`Audacity` ... nahrávání, editování, efekty a práce se zvukem ve zvukovém souboru
