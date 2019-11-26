Tools for prepare, testing, building and publication application.

Supported OS: Windows,  Mac OS and Linux

Installation

    haxelib install pony
    haxelib run pony

Create project file

    cd PROJECT_PATH
    pony create PROJECT_TYPE PROJECT_NAME

Project types: server, node, heaps, heapsxml, pixi, xmlpixi, js, neko, electron, pixielectron, monacoelectron, cc, cordova

Then open pony.xml in editor

Xml configuration contains sections for pony tools modules.

Tools configuration sections:
* [Server section](./Server-section)
* [Prepare sections](./Prepare-sections)
* [Build sections](./Build-sections)
* [Post build sections](./Post-build-sections)