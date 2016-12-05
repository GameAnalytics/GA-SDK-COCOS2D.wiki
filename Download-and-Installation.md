To download the SDK use this link or use the **Download ZIP** button from the repository.

[![](http://public.gameanalytics.com/resources/images/sdk_doc/general/btn_download.png)](https://github.com/GameAnalytics/GA-SDK-COCOS2D/archive/master.zip)

Unzip the downloaded .zip and place folders in your Cocos2D project as described below.

C++
---
###Copying files
Copy all the files/folders inside the **cpp/Classes** folder and paste them here:

- **[CPP_PROJECT_ROOT_FOLDER]/Classes**

<br>
Copy the **gameanalytics** folder found inside the **cpp/proj.android-studio/app/jni** and paste it here:

- **[CPP_PROJECT_ROOT_FOLDER]/proj.android-studio/app/jni** 

<br>
Copy all the files inside the **cpp/proj.ios_mac/ios** folder and paste them here:

- **[CPP_PROJECT_ROOT_FOLDER]/proj.ios_mac/ios**

<br>
Copy all the files inside the **cpp/proj.ios_mac/mac** folder and paste them here:

- **[CPP_PROJECT_ROOT_FOLDER]/proj.ios_mac/mac**

<br>
Copy the **libs** folder inside the **cpp/proj.win32** folder and paste it here:

- **[CPP_PROJECT_ROOT_FOLDER]/proj.win32**

<br>
Copy the **libs** folder inside the **cpp/proj.win10** folder and paste it here:

- **[CPP_PROJECT_ROOT_FOLDER]/proj.win10/[WIN10_PROJECT_NAME]**

JS
--- 

###Copying files
Copy all the files inside the **js/src** folder and paste it here:

- **[JS_PROJECT_ROOT_FOLDER]/src**

<br>
Copy all the files/folders inside the **js/frameworks/runtime-src/Classes** folder and paste them here:

- **[JS_PROJECT_ROOT_FOLDER]/frameworks/runtime-src/Classes**

<br>
Copy the **gameanalytics** folder found inside the **js/frameworks/runtime-src/proj.android-studio/app/jni** and paste it here:

- **[CPP_PROJECT_ROOT_FOLDER]/js/frameworks/runtime-src/proj.android-studio/app/jni** 

<br>
Copy all the files inside the **js/frameworks/runtime-src/proj.ios_mac/ios** folder and paste them here:

- **[JS_PROJECT_ROOT_FOLDER]/js/frameworks/runtime-srcproj.ios_mac/ios**

<br>
Copy all the files inside the **js/frameworks/runtime-src/proj.ios_mac/mac** folder and paste them here:

- **[JS_PROJECT_ROOT_FOLDER]/js/frameworks/runtime-srcproj.ios_mac/mac**

<br>
Copy the **libs** folder inside the **js/frameworks/runtime-src/proj.win32** folder and paste it here:

- **[JS_PROJECT_ROOT_FOLDER]/frameworks/runtime-src/proj.win32**

###Modifying files

####[JS_PROJECT_ROOT_FOLDER]/project.json
Add the following line in the **jsList** section:

- **"src/GameAnalyticsJS_api.js"**

<br>
####[JS_PROJECT_ROOT_FOLDER]frameworks/runtime-src/Classes
Include the following header:

``` c++
#include "jsbindings/GameAnalyticsJS.hpp"
```

Add the following line in the **applicationDidFinishLaunching()** method:

``` c++
sc->addRegisterCallback(register_all_GameAnalyticsJS);
```

<br><br>
[**NEXT &nbsp;→**](Configure Android Studio)