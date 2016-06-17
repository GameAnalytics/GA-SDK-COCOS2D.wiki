To download the SDK use this link or use the **Download ZIP** button from the repository.

[![](http://public.gameanalytics.com/resources/images/sdk_doc/general/btn_download.png)](https://github.com/GameAnalytics/GA-SDK-COCOS2D/archive/master.zip)

Unzip the downloaded .zip and place them like in your Cocos2D project:

**Clases**<br>
Copy all the files inside the **Classes** folder and paste them here:

- **[PROJECT_ROOT_FOLDER]/Classes**

**proj.android-studio/app/jni**<br>
Copy the **gameanalytics** folder found inside the **proj.android-studio/app/jni** and paste it here:

- **[PROJECT_ROOT_FOLDER]/proj.android-studio/app/jni** 

**proj.ios_mac**
Copy **libGameAnalytics.a** found inside the **proj.ios_mac** and paste it here:

- **[PROJECT_ROOT_FOLDER]/proj.ios_mac** 

**proj.ios_mac/ios**
Copy all the files inside the **proj.ios_mac/ios** folder and paste them here:

- **[PROJECT_ROOT_FOLDER]/proj.ios_mac/ios**

<br>
###Android
Modify the following files:

Add the following to the repositories inside **[PROJECT_ROOT_FOLDER]/proj.android-studio/build.gradle**:<br>

``` gradle
maven { url 'http://maven.gameanalytics.com/release' }
```

Add the following to the dependencies inside **[PROJECT_ROOT_FOLDER]/proj.android-studio/app/build.gradle**:<br>

``` gradle
// use latest version instead version number in this example
compile 'com.gameanalytics.sdk:gameanalytics-android:3.2.4'
```

Add the following to LOCAL_SRC_FILES inside **[PROJECT_ROOT_FOLDER]/proj.android-studio/app/jni/Android.mk**:<br>

``` mk
gameanalytics/GameAnalyticsJNI.cpp \
../../../Classes/GameAnalytics.cpp
```

and the following to LOCAL_C_INCLUDES:

``` mk
$(LOCAL_PATH)/gameanalytics
```

<br>
###iOS
Open and modify the .xcodeproj file inside **[PROJECT_ROOT_FOLDER]/proj.ios_mac/** with the following:

- Add **libGameAnalytics.a** and **libsqlite3.tbd** to **Link Binary with Libraries**
- Add all *.cpp**, **.mm** and **.h** files from **Classes** and **proj.ios_mac/ios** to the project

<br><br>
[**NEXT &nbsp;→**](Configure Android Studio)