---
title: Node-Red
---

## Externí odkazy

[Seznam příkazů a objektů](http://ss64.com/vb/)  
[Skriptování na MS](http://technet.microsoft.com/en-us/library/ee198844.aspx)  

## Instalace offline (na intranetu)

`npm install -g npmbox` ... instalace balíčku npmbox  
`npmbox npmbox` ... stáhne npmbox a závislosti do balíčku  
`npm install pm2 -g` ... nainstaluje se libovolný balík, třeba pm2  
`npmbox pm2` ... zabalí se nainstalovaný balík  
`scp npmbox.npmbox pm2.npmbox root@offline-server:.` ... přetáhne balíčky npmbox.npmbox a pm2 na vzdálený offline server  
`ssh  root@offline-server` ... připojíme se k serveru  
`tar --no-same-owner --no-same-permissions -xvzf npmbox.npmbox` ... rozbalí se archiv  
`npm install --global --cache ./.npmbox.cache --optional --cache-min 99999999999 --shrinkwrap false npmbox` ... nainstaluje se obsah balíčku npmbox  
`npmunbox pm2.npmbox --global` ... nainstaluje se pm2 z balíčku  

#### Jiný způsob

npm cache clear  
npm install -g **package.x.y.z**  
scp -R /.npm/* **/cache-whatever-folder**  
npm cache clear  
npm install --global --cache **/cache-whatever-folder** --optional --cache-min 99999999999 --shrinkwrap false **package.x.y.z**  

[offline-npm](https://www.npmjs.com/package/offline-npm) ... další alternativa  

## Nastavení, bezpečnost

[node-red](https://gist.github.com/DaveThw/da394c8d04fa2bba55ac) ... skript pro službu systemd (systemctl)  
/usr/local/lib/node_modules/node-red/settings.js ... globální nastavení  
~/.node-red/settings.js ... lokální nastavení  
cd /usr/local/lib/node_modules; node -e "console.log(require('bcryptjs').hashSync(process.argv[1], 8));" "aaa" ... vygeneruje heslo  
openssl genrsa -out privkey.pem  
openssl req -new -x509 -key privkey.pem -out cert.pem -days 1095  
[Nastaveni https, ldap, ...](http://www.hardill.me.uk/wordpress/2015/05/11/securing-node-red/)  
[Reverse proxy](https://openenergymonitor.org/forum-archive/node/12489.html) pro Node-RED  

## Administrace

[How to backup flows and related configuration](https://github.com/node-red/cookbook.nodered.org/wiki/How-to-backup-flows-and-related-configuration) ... zálohování a obnova Node-RED  

## Proměnné

context.get('count') ... načte proměnnou count (lokální v nodu)  
flow.set('count', hodnota) ... zapíše do proměnné count hodnotu proměnné hodnota (lokální v celém flow)  
global.get('count') ... načte globální proměnnou count  
return {payload : msg.payload.a.b[1].cislo } vrátí hodnotu načtenou ze vstupu (msg.payload), a protože jde o objekt, odkazuje se na konkrétní vlastnost objektu  

## Email

```js
msg = {
 payload : "Obsah mailu" + Date().toString(),
 topic : "Subject",
 to : "1@a.b, 2@a.b",
 cc : "3@a.b"
 bcc : "4	@a.b"
};
return m sg
```

## Bloky (flows)

[forEach (array iteration & completion)](https://flows.nodered.org/flow/43501a1b424434de0ffb)  
[node-red-contrib-actionflows](https://flows.nodered.org/node/node-red-contrib-actionflows)  
[GPIOd](https://flows.nodered.org/node/node-red-node-pi-gpiod) - ovládání sběrnice GPIO na Raspberry Pi  

## Příklady

### Webové stránky

[Node-red web page – an example to get you started](http://l0l.org.uk/2014/01/simple-node-red-web-page/) - jednoduché webové stránky s daty z časovače  
[Work with cookies](https://cookbook.nodered.org/http/work-with-cookies) - ukázka práce s cookies  
[How to Build a Great Chat Application With Node-RED and Websockets](http://developers.sensetecnic.com/article/sentiment-chat-with-node-red/)  
[A Node-RED web user interface builder](https://github.com/TotallyInformation/node-red-contrib-uibuilder) - vytváření uživatelského prostředí s Node-RED – příklad s jQuery, Riot, MoonJS a Umbrella JS  

### MongoDB

[Workflow based visual programming with Node Red](https://medium.com/@motiooon/workflow-based-visual-programming-with-node-red-81b720359c7) Práce s MongoDB  
[Mongodb et Node-red](http://www.rgot.org/mongodb-et-node-red/) ... videa od Françoise Riotte  

### Ostatní

[Node-RED Design Patterns](https://medium.com/node-red/node-red-design-patterns-893331422f42) ... popisy konstrukcí Node-RED  
[Node-RED Forms and Templates](https://www.coursera.org/learn/developer-nodered/lecture/sxBvz/node-red-forms-and-templates)  
[Node-RED Dashboard Template Examples (AngularJS)](https://totallyinformation.github.io/nr-qa/dashboard-template-examples.html)  
[Authenticating Node-RED with JSONWebToken](https://www.compose.com/articles/authenticating-node-red-with-jsonwebtoken/) - popis i animované obrázky  
[Authenticating Node-RED using JSONWebToken - Part 2](https://www.compose.com/articles/authenticating-node-red-using-jsonwebtoken-part-2/) - popis i animované obrázky  
[5-minute Signup Forms with Node-RED and Compose](https://www.compose.com/articles/5-minute-signup-with-node-red-and-compose/) - popis i animované obrázky  
[Power Prototyping with MongoDB and Node-RED](https://www.compose.com/articles/power-prototyping-with-mongodb-and-node-red-2/) - popis i animované obrázky  
[Quick Connections for MongoDB with Node-RED](https://www.compose.com/articles/quick-connections-for-mongodb-with-node-red/) - popis i animované obrázky  
