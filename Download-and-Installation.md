To download the SDK use this link or use the **Download ZIP** button from the repository.

[![](http://public.gameanalytics.com/resources/images/sdk_doc/general/btn_download.png)](https://github.com/GameAnalytics/GA-SDK-COCOS2D/archive/master.zip)

Unzip the downloaded .zip and place folders in your Cocos2D project as described below.

- [C++](#c)
- [JS](#js)
- [Lua](#lua)
- [Cocos Creator (HTML5)](#cocos-creator-html5)

C++
---
### Copying files
Copy all the files/folders inside the **Classes** folder and paste them here:

- **[CPP_PROJECT_ROOT_FOLDER]/Classes**

&nbsp;

Copy the **gameanalytics** folder found inside the **proj.android-studio/app/jni** and paste it here:

- **[CPP_PROJECT_ROOT_FOLDER]/proj.android-studio/app/jni** 

&nbsp;

Copy all the files inside the **proj.ios_mac/ios** folder and paste them here:

- **[CPP_PROJECT_ROOT_FOLDER]/proj.ios_mac/ios**

&nbsp;

Copy all the files inside the **proj.ios_mac/mac** folder and paste them here:

- **[CPP_PROJECT_ROOT_FOLDER]/proj.ios_mac/mac**

&nbsp;

Copy the **libs** folder inside the **proj.win32** folder and paste it here:

- **[CPP_PROJECT_ROOT_FOLDER]/proj.win32**

&nbsp;

Copy the **libs** folder inside the **proj.win10** folder and paste it here:

- **[CPP_PROJECT_ROOT_FOLDER]/proj.win10/[WIN10_PROJECT_NAME]**

&nbsp;

Copy the **libs** folder inside the **proj.tizen** folder and paste it here:

- **[CPP_PROJECT_ROOT_FOLDER]/proj.tizen**

&nbsp;

Copy the **libs** folder inside the **proj.linux** folder and paste it here:

- **[CPP_PROJECT_ROOT_FOLDER]/proj.linux**

JS
--- 

### Copying files
Copy all the files inside the **js/src** folder and paste it here:

- **[JS_PROJECT_ROOT_FOLDER]/src**

&nbsp;

Copy all the files/folders inside the **js/frameworks/runtime-src/Classes** folder and paste them here:

- **[JS_PROJECT_ROOT_FOLDER]/frameworks/runtime-src/Classes**

&nbsp;

Copy the **gameanalytics** folder found inside the **proj.android-studio/app/jni** and paste it here:

- **[JS_PROJECT_ROOT_FOLDER]/frameworks/runtime-src/proj.android-studio/app/jni** 

&nbsp;

Copy all the files inside the **proj.ios_mac/ios** folder and paste them here:

- **[JS_PROJECT_ROOT_FOLDER]/frameworks/runtime-srcproj.ios_mac/ios**

&nbsp;

Copy all the files inside the **/proj.ios_mac/mac** folder and paste them here:

- **[JS_PROJECT_ROOT_FOLDER]/frameworks/runtime-srcproj.ios_mac/mac**

&nbsp;

Copy the **libs** folder inside the **proj.win32** folder and paste it here:

- **[JS_PROJECT_ROOT_FOLDER]/frameworks/runtime-src/proj.win32**

&nbsp;

Copy the **libs** folder inside the **proj.linuz** folder and paste it here:

- **[JS_PROJECT_ROOT_FOLDER]/frameworks/runtime-src/proj.linux**

&nbsp;

### Modifying files
#### [JS_PROJECT_ROOT_FOLDER]/project.json

Add the following line in the **jsList** section:

- "src/ga_enums.js"

&nbsp;

#### [JS_PROJECT_ROOT_FOLDER]/frameworks/runtime-src/Classes/AppDelegate.cpp
Include the following header:

``` c++
#include "jsbindings/GameAnalyticsJS.hpp"
```

Add the following line in the **applicationDidFinishLaunching()** method:

``` c++
sc->addRegisterCallback(register_all_GameAnalyticsJS);
```

Lua
---
### Copying files
Copy all the files inside the **lua/src** folder and paste it here:

- **[LUA_PROJECT_ROOT_FOLDER]/src**

&nbsp;

Copy all the files/folders inside the **lua/frameworks/runtime-src/Classes** folder and paste them here:

- **[LUA_PROJECT_ROOT_FOLDER]/frameworks/runtime-src/Classes**

&nbsp;

Copy the **gameanalytics** folder found inside the **proj.android-studio/app/jni** and paste it here:

- **[LUA_PROJECT_ROOT_FOLDER]/frameworks/runtime-src/proj.android-studio/app/jni** 

&nbsp;

Copy all the files inside the **proj.ios_mac/ios** folder and paste them here:

- **[LUA_PROJECT_ROOT_FOLDER]/frameworks/runtime-srcproj.ios_mac/ios**

&nbsp;

Copy all the files inside the **/proj.ios_mac/mac** folder and paste them here:

- **[LUA_PROJECT_ROOT_FOLDER]/frameworks/runtime-srcproj.ios_mac/mac**

&nbsp;

Copy the **libs** folder inside the **proj.win32** folder and paste it here:

- **[LUA_PROJECT_ROOT_FOLDER]/frameworks/runtime-src/proj.win32**

&nbsp;

Copy the **libs** folder inside the **proj.linux** folder and paste it here:

- **[LUA_PROJECT_ROOT_FOLDER]/frameworks/runtime-src/proj.linux**

### Modifying files
#### [LUA_PROJECT_ROOT_FOLDER]/frameworks/runtime-src/Classes/AppDelegate.cpp
Include the following header:

``` c++
#include "luabindings/GameAnalyticsLua.hpp"
```

Add the following line in the **applicationDidFinishLaunching()** method:

``` c++
register_all_GameAnalyticsLua(L);
```

Cocos Creator (HTML5)
---

If you use Cocos Creator to build to HTML5 you can use our JavaScript SDK and install it like this by running the following command from the project root folder:

``` shell
npm install gameanalytics
```

And use it like this:

``` javascript
var ga = require('gameanalytics');

ga.GameAnalytics.setEnabledInfoLog(true);
```

&nbsp;

[**NEXT &nbsp;→**](Configure-Android-Studio)