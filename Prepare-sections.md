That sections for prepare project for build with some libs and assets.

Libs can be downloaded or installed.

Example:
```xml
<haxelib>
    <lib>LIBRARY_NAME</lib>
    <!-- Pixi example: -->
    <lib>pixijs 4.5.5</lib>
</haxelib>

<download path="DOWNLOADS_PATH/">
    <unit url="DOWNLOAD_URL" />
    <unit
        url="DOWNLOAD_URL_PART{v}DOWNLOAD_URL_PART"
        v="VERSION" check="STABLE_FILE_DATA{v}STABLE_FILE_DATA" />
    <!-- Pixi example: -->
    <unit
        url="https://pixijs.download/v{v}/pixi.min.js"
        check="pixi.js - v{v}" v="4.5.3" />
</download>

<poeditor>
    <token>TOKEN</token>
    <id>ID</id>
    <path>PATH_TO_JSON_FILES</path>
    <list>
        <FILE_NAME>LANG_ID</FILE_NAME/>
    </list>
</poeditor>
```

Command for run prepare module:

    pony prepare
