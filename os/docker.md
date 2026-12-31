---
title: Docker
---

## Externí odkazy

[Docker - FAQ](http://prakhar.me/docker-curriculum/)  

## Konfigurace

`export DOCKER_HOST=ssh://user@server` ... docker příkaz se bude vykonávat vzdáleně na zadaném serveru  
`.docker/config.json` ... konfigurace docker clienta  
`docker info` ... ukáže informace o Dockeru: verze, IP adresy, certifikáty atd.  
`docker system info` ... to samé jako `docker info`  
`docker system df` ... informace o místu na disku, co docker zabírá  
`docker system events` ... sledování událostí v reálném čase  

## Nástroje

[portainer](http://portainer.io) ... grafická administrace Dockeru, Swarmu, Kubernetes, Nomad  
`buildah` ... nástroj na buildování a odesílání Docker obrazů  
`kaniko` ... jako buildah – nástroj na buildování a odesílání Docker obrazů  

## Služba docker

`systemctl start docker.io`  
`rm -rf /var/lib/docker/aufs` ... v případě problému se startem je toto oprava  

## Obrazy

`docker search centos` ... hledá CentOS obrazy na [hub.docker.com/_/centos/](https://hub.docker.com/_/centos/)  
`docker pull centos:7` ... stáhne CentOS obraz z [hub.docker.com/_/centos/](https://hub.docker.com/_/centos/)  
`docker pull` [`jdeathe/centos-ssh`](https://hub.docker.com/r/jdeathe/centos-ssh/) ... CentOS 7 + ssh  
`docker images` ... seznam obrazů  
`docker image rm b46fb5eafd46` ... smaže obraz b46fb5eafd46  
`docker history centos:7` ... historie obrazu (kdy se dělaly jaké úpravy)  
`docker inspect centos:7` ... podrobné informace o obrazu, jako třeba obsah Docker souboru  
`docker tag b46fb5eafd46 server:port/image:3.3.0` ... přidá tag, repozitář server:port/image, verze 3.3.0  

## Kontejnery

`docker` [`run`](https://docs.docker.com/engine/reference/run/) `-i -t -p 80:80 d4350798c2ee /bin/bash` ... spustí kontejner s příkazem bash  
`docker run --mount type=bind,source=/mnt/docker1,target=/data,readonly --name "kontejner_s_diskem" kontejner1` ... vytvoří nový kontejner z obrazu kontejner1, pojmenuje ho a namountuje disk  
`docker run --mount source=myvol2,target=/app kontejner` ... vytvoří kontejner s namountovaným volume  
`docker run -v myvol:/app kontejner` ... to samé  
`docker run --rm -it --cap-add=SYS_ADMIN debian:jessie` ... spustí docker se SYS_ADMIN právy (možnost mountovat file systémy a jiné)  
`docker run --user root --name mujkontejner -p 8000:8000 nginx` ... spustí kontejner pod rootem, nastaví jméno kontejneru a publikaci portů  
[`docker ps -a`](https://docs.docker.com/engine/reference/commandline/ps/) ... vylistuje kontejnery  
`docker ps -a -q -f ancestor=image1` ... vylistuje jen kontejnery vzniklé z obrazu image1, zobrazí jen ID (lze kombinovat s `docker rm` atd.)  
`docker start 3a09b2588478` ... spustí kontejner  
`docker stop 3a09b2588478` ... ukončí kontejner  
`docker rm -f 3a09b2588478` ... smaže kontejner, i pokud jede  
`docker attach 3a09b2588478` ... připojí se ke kontejneru  
`docker exec -i 3a09b2588478 /bin/bash` ... spustí interaktivně na kontejneru bash  
`docker commit 3a09b2588478 ubuntu:14.04` ... uloží kontejner jako nový image  
`docker container ls -a` ... seznam všech kontejnerů, včetně zastavených  
`docker logs --since=-2h 3a09b2588478` ... výpis konzole kontejneru za poslední 2 hodiny  

## volumes - disky

`docker volume create my-vol` ... vytvoří nový volume  
`docker volume inspect my-vol` ... ukáže informace o volume  
`docker volume ls` ... vylistuje jednotky  
`docker volume rm my-vol` ... smaže volume  

## config - konfigurační soubory pro kontejnery

`docker config ls` ... seznam uložených konfigurací  
`docker config inspect aaa` ... ukáže konkrétní konfiguraci  

## network

`docker network ls` ... seznam síťových služeb  
`docker network inspect ingress` ... konfigurace síťové služby  

## Export/import

`docker import /tmp/kontejner.tgz` ... naimportuje kontejner ze souboru  
`docker import --message "kontejner s debug parametrem" --change "ENV DEBUG 1" http://tomas.lipensky.cz/kontejner.tgz` ... import z URL, komentář a změna v kontejneru  
`tar -c . | docker import - importovanykontys` ... import z aktuálního adresáře  
`docker export kontejner1 > kontejner1.tar` ... export kontejneru do souboru  
`docker export --output="kontejner2.tar" kontejner2` ... export do souboru  

## Docker Swarm

Docker swarm umožňuje propojit a administrovat Docker na více nodech  
`docker node ls` ... seznam nodů  
`docker node ps <node>` ... seznam kontejnerů na serveru `<node>`  
`docker node ps $(docker node ls -q)` ... seznam kontejnerů na všech serverech (nodech) na swarmu  
`docker node ps $(docker node ls -q) --filter desired-state=Running | uniq` ... jako předchozí, ukáže jen jedoucí kontejnery  
`docker service ls` ... seznam kontejnerů jedoucích v celém swarmu  
`docker swarm ca` ... certifikát swarmu  
`docker swarm join` ... připojení nodu do Swarmu  
`docker swarm leave` ... odpojení od swarmu  

## Dockerfile

Soubor, ze kterého se buildují další images

```dockerfile
FROM local/c7-systemd
RUN yum -y install httpd; yum clean all; systemctl enable httpd.service
EXPOSE 80
CMD ["/usr/sbin/init"]
```

`docker build --rm -t local/c7-systemd-httpd` ... vytvoří z obrazu jiný obraz, provede příkazy z Dockerfile  

## Docker pod Windows

`(Get-Item "HKLM:SOFTWARE\Microsoft\Windows NT\CurrentVersion").GetValue('ReleaseID')` ... např. 1709  
`docker search microsoft/` ... seznam dostupných obrazů z Microsoftu  
`docker image pull microsoft/nanoserver:1709` ... stažení obrazu pro tento systém  
`docker image pull microsoft/powershell` ... stáhne poslední verzi obrazu, nemusí podporovat tuto verzi Windows  
`docker run -it -u Administrator microsoft/powershell cmd` ... spustí obraz pod administrátorem (nelze spustit přímo powershell)  

SFTP kontejner – ukázka:

```dockerfile
FROM microsoft/powershell:nanoserver-1803
SHELL ["pwsh.exe", "-command"]
ENV ProgramFiles="C:\Program Files"
RUN mkdir /tmp
RUN [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; Invoke-WebRequest -uri  https://github.com/PowerShell/Win32-OpenSSH/releases/download/v7.9.0.0p1-Beta/OpenSSH-Win64.zip -outFile /tmp/OpenSSH-Win64.zip;
RUN Expand-Archive -Path /tmp/OpenSSH-Win64.zip -DestinationPath /;
RUN mkdir C:/Programdata/ssh; mkdir /payment-la
COPY sshd_config /Programdata/ssh/sshd_config
RUN cd OpenSSH-Win64; & ./ssh-keygen.exe -A;
#RUN net user tomas tomas123 /ADD
CMD ["C:\\OpenSSH-Win64\\sshd.exe", "-d", "-f", "C:\\Programdata\\ssh\\sshd_config"]
```
