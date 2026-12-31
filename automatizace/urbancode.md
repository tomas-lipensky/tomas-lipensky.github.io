---
title: urbancode
---

## UrbanCode

Integrační a automatizační nástroj (CI - Continuous Integration, Configuration Management, Application Release Automation), původně [AnthillPro](https://en.wikipedia.org/wiki/AnthillPro), poté UrbanCode.  

Komponenty: UrbanCode Build, UrbanCode Deploy (uDeploy), UrbanCode Release  

## Odkazy

[developer.ibm.com/urbancode/](https://developer.ibm.com/urbancode/) ... domovská stránka  
[Malé EDU o mDeploy](http://w3.devops.ibm.com/devops/#/toolchain/advanced/ucd)  
[Objednání uDeploy na IBM Cloudu](http://w3.devops.ibm.com/devops/#/toolchain/onboard)  
[uDeploy na DW](https://developer.ibm.com/urbancode/products/urbancode-deploy/) - trial, info, architektura, atd.  
[developer.ibm.com/urbancode/blog/](https://developer.ibm.com/urbancode/blog/) ... blog projektu  
[UrbanCode Deploy with Patterns](http://www.ranger4.com/blog/bid/76646/UrbanCode-Deploy-with-Patterns) ... Ranger4.com - portal o DevOps  
[Porovnání UrbanCode s Jenkinsem a nástroji pro správu konfigurace](http://www.ranger4.com/blog/jenkins-chef-puppet-and-ansible-and-urbancode-devops-happy-together)  
[FAQ na DW](https://developer.ibm.com/answers/smart-spaces/23/urbancode.html)  
[SlideShare - UrbanCode Deploy course and product overview slides](http://www.slideshare.net/ibmrational/urbancode-deploy-course-and-product-overview-slides)  
[YouTube -  IBM UrbanCode Deploy 6.0.1 Concepts and Demonstration for Beginners](https://www.youtube.com/watch?v=uDTmFFH24Xo)  
[DW - UrbanCode Release and Deploy Learning Roadmap](https://www.ibm.com/developerworks/mydeveloperworks/activities/service/html/mainpage#activitypage%2C657e717a-8c4a-4835-a1c1-c65fbd226103)  
[IBM UrbanCode Deploy: Building Continuous Delivery Pipeline](https://www.youtube.com/watch?v=ip9HxkZSGjw&t=314s) - ukázka pipeline UCD  

## [uDeploy](http://www.ranger4.com/blog/bid/76893/What-is-UrbanCode)

- Automatické nasazování a rollbacky v případě potřeby
- nasazení konfigurace napříč různými servery, službami a vrstvami
- integrace s middlewarem, cloudem a virtualizací
- přehled nasazení, historie, reporting, bezpečnost, inventář
- jednoduchý návrhář procesů - drag & drop
- podpora škálovatelnosti a vysoké dostupnosti (HA)
- podpora procesů - schvalování atd.
- [Agentové a bezagentové nasazování](http://www.ranger4.com/blog/bid/75183/Agents-to-be-or-not-to-be-in-IBM-UrbanCode)
- [Podpora pluginů](http://www.ranger4.com/blog/bid/75217/All-About-UrbanCode-Plugins), [pluginy ke stažení](https://developer.ibm.com/urbancode/plugins/)

## Školení

[Youtube - uDeploy v4.8 3-day training (part 1 of 6)](https://www.youtube.com/watch?v=lUNPm1T0LHY)  
[Youtube - uDeploy v4.8 3-day training (part 2 of 6)](https://www.youtube.com/watch?v=0dPntG_svsE)  
[Youtube - uDeploy v4.8 3-day training (part 3 of 6)](https://www.youtube.com/watch?v=tNU5R10ReNY)  
[Youtube - uDeploy v4.8 3-day training (part 4 of 6)](https://www.youtube.com/watch?v=miLBQNRgl-c)  
[Youtube - uDeploy v4.8 3-day training (part 5 of 6)](https://www.youtube.com/watch?v=A1BP-dNog0w)  
[Youtube - uDeploy v4.8 3-day training (part 6 of 6)](https://www.youtube.com/watch?v=Azw6yw69G70)  
[UrbanCode and Jenkins Webcast](https://www.youtube.com/watch?v=slEQ88zDtzY)  

## [uRelease](http://www.ranger4.com/blog/bid/76893/What-is-UrbanCode)

- Na potlačení rizik spojených s vydáváním nových verzí
- Plánování, dohled nad projekty, přehled verzí, analýza vlivu, lessons learned, závislosti atd.

## udclient

`udclient -username jsmith -password passwd -weburl https://myserver.example.com:8443 addTagToApplication -application JPetStore -tag Tag1` ... Java interpret pro komunikaci s UCD pomocí REST API (`/cli/`), výstup v JSON  

## URL - REST API - /cli/

výstup v JSON, nové podporované REST API

`/cli/application.wadl` ... definice REST API  
`IP:8443/cli/applications` ... seznam aplikací  
`IP:8443/cli/component` ... seznam komponent  
IP:8443/cli/resource  
`/cli/application/environmentsInApplication?application=JPetStore` ... vypíše prostředí v aplikaci  
`https://IP:8443/cli/resource/tag?resource=/SYSTEM/lnx024`  
`https://IP:8443/cli/application/info?application=APLIKACE` ... informace o aplikaci  

## URL - interní REST API - /rest/deploy

výstup v JSON, staré REST API používané webovým portálem, nepodporované podporou IBM

`IP:8080/landscaper` ... IBM UrbanCode Deploy with Patterns server – design server  
`IP:8443/rest/deploy/application` ... [REST API](https://www.ibm.com/support/knowledgecenter/SS4GSP_6.2.1/com.ibm.udeploy.reference.doc/topics/rest_api_ref_commands.html) - seznam aplikací  
/rest/application.wadl  
IP:8443/rest/deploy/application/[import](https://developer.ibm.com/answers/questions/261232/how-to-import-a-component-into-ucd-via-the-command.html)?upgradeType=USE_EXISTING_IF_EXISTS&processUpgradeType=USE_EXISTING_IF_EXISTS”  
`IP:8443/rest/deploy/application/AP_ID/export` ... export aplikace do JSON  
`/rest/deploy/applicationProcessRequest/table` ...  
`/rest/deploy/applicationProcessRequest/table?filterFields=application.id&filterValue_application.id=155d0e05-52e0-4d7b-87e2-8de4c684c7b8&filterType_application.id=eq&filterClass_application.id=UUID` ... filtrování ([více](https://developer.ibm.com/urbancode/docs/paging-results-rest-api/))  
/rest/deploy/applicationProcessRequest//properties  
`IP:8443/rest/deploy/component` ... seznam komponent  
/rest/deploy/version  
`IP:8443/rest/deploy/component?filterFields=name&filterValue_name=JPetStore&filterType_name=like&filterClass_name=String` ... filtr pro výpis ([více](https://developer.ibm.com/urbancode/docs/filtering-results-rest-api/))  
`IP:8443/rest/deploy/component?name=abcd` ... informace o aplikaci se jménem abcd  
:8443/rest/deploy/version  

## Procedury

proměnné: ${d:PROMENNA} nebo ${PROMENNA}  
pracovní adresář: /opt/ibm-ucd/agent/bin
