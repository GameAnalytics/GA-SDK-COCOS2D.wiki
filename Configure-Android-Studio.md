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

<br>
**[PROJECT_ROOT_FOLDER]/proj.android-studio/app/jni/Android.mk**:<br>
Add the following to LOCAL_SRC_FILES:

``` mk
gameanalytics/GameAnalyticsJNI.cpp \
../../../Classes/GameAnalytics.cpp
```

and the following to LOCAL_C_INCLUDES:

``` mk
$(LOCAL_PATH)/gameanalytics
```

### Orientation change configuration
If your game can change orientation then each time the orientation changes it will cause the activity to destroy and be recreated. This will **create a new session** in the SDK. To avoid this it is **very important** to add the following line along with your activity entry in the AndroidManifest.xml file

```xml
android:configChanges="orientation|screenSize|keyboardHidden"
```

Here is an example of an activity entry inside the AndroidManifest.xml
```xml
<activity
    android:name=".MainActivity"
    android:configChanges="orientation|screenSize|keyboardHidden"
    android:label="@string/app_name" >
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>
</activity>
```

<br>
Now you are ready to write some code!

<br><br>
[**NEXT &nbsp;→**](Configure XCode)