<p align="center"><img width="65%" src="http://qlex.ru/pony_logo_hor.svg?v=1"/></p>

Pony is a set of tools for developing, preparing, building, testing and publishing projects.

It can be used for creating NodeJS, PHP, PixiJS, OpenFL, Unity3D, Flash, Electron, Cordova, and Cocos Creator applications.

It works on servers or client-side.

The library has an XML-based UI building system and components, a powerful event system, and many utility functions.

Installation
============
Stable version

    haxelib install pony

Unstable version

    haxelib git pony https://github.com/AxGord/Pony

Install Pony Tools

    haxelib run pony

Silent install example

    haxelib run pony install +code -code-insiders +npm +userpath -nodepath +ponypath

`+` - enable option

`-` - disable option

`code` - Install Visual Studio Code recommended plugins

`code-insiders` - Install Visual Studio Code Insiders recommended plugins

`npm` - Install NPM (Node Package Manager) modules

`userpath` - Set user paths

`nodepath` - Set user path to node_modules, only for Windows

`ponypath` - Set user path to pony.exe, only for Windows

CI install example

    haxelib run pony install -code -code-insiders +npm +userpath

Pony works with:
==============
* [HUGS (Haxe Unity Glue...Stuff!)](https://github.com/proletariatgames/HUGS)
* [Pixi.js](https://github.com/pixijs/pixi-haxe)
* [Node.js](https://github.com/dionjwa/nodejs-std)
* [Lime or OpenFL](https://github.com/openfl/openfl)
* [Adobe Animate CC (Flash Professional)](http://www.adobe.com/products/animate.html)
* [FlashDevelop Haxe Upgrade Pack](https://github.com/AxGord/FD-Haxe-Up)
* [Base files for PonyNode site engine](https://github.com/AxGord/PonyNode)
* [haxe-continuation](https://github.com/Atry/haxe-continuation)

Sometimes you will need NPM:
------------------
* [node-midi](https://github.com/justinlatimer/node-midi)
* [node-mysql](https://github.com/felixge/node-mysql)
* [send](https://github.com/pillarjs/send)
* [NodeJS Library for Facebook](https://github.com/node-facebook/facebook-node-sdk)
* [SPDY Server for node.js](https://github.com/indutny/node-spdy)