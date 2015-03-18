# hiredis-node on windows

## Background

According to https://github.com/redis/hiredis-node/issues/46, original hiredis-node isn't designed for windows. However with MS' effort, redis actually has a version for windows so there's https://github.com/koenvandesande/hiredis, the fork of hiredis-node on windows.

`git clone --recursive https://github.com/koenvandesande/hiredis.git`

`node "C:\tools\nodejs\node_modules\npm\bin\node-gyp-bin\\..\..\node_modules\node-gyp\bin\node-gyp.js" configure`

`node "C:\tools\nodejs\node_modules\npm\bin\node-gyp-bin\\..\..\node_modules\node-gyp\bin\node-gyp.js" build`

## Build issues

* **MSBUILD : error MSB3411: Could not load the Visual C++ component "VCBuild.exe".**

  `npm install socket.io --msvs_version=2013`

* **error C2504: 'ObjectWrap' : base class undefined**

* **'ThrowException' : is not a member of 'v8'**

  According to https://github.com/TooTallNate/ansi-canvas/issues/7, this seems to be related to nodejs backwords compatibility issue...

  Checking .travis.yml file for such information. For this particular component, it supports v10, v8 and v6. Package.json only says ">=6.0.0" for nodejs engine.