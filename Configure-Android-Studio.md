Modify the following files:

<br>
**[PROJECT_ROOT_FOLDER]/proj.android-studio/build.gradle**:<br>
Add the following to the repositories: 

``` gradle
maven { url 'http://maven.gameanalytics.com/release' }
```

Set:
``` gradle
compileSdkVersion 23
buildToolsVersion "23.0.1"
targetSdkVersion 23
```

<br>
**[PROJECT_ROOT_FOLDER]/proj.android-studio/app/build.gradle**:<br>
Add the following to the dependencies: 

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

<br><br>
[**NEXT &nbsp;→**](Configure XCode)