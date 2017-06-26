> ℹ️  Requirements:
>
> Ice Cream Sandwich 4.0 (API level 14) and up

## Modifying files

### proj.android-studio/build.gradle

In the **[PROJECT_ROOT_FOLDER]/proj.android-studio/build.gradle** file add the following to the repository section (under allprojects). 

``` gradle
maven { url 'http://maven.gameanalytics.com/release' }
```

In the same file you should make sure the following settings are at least supporting **version 24** for your app.  

``` gradle
compileSdkVersion 24
buildToolsVersion "24.0.2"
targetSdkVersion 24
```

&nbsp;

### proj.android-studio/app/build.gradle
In the **[PROJECT_ROOT_FOLDER]/proj.android-studio/app/build.gradle** file add the following to the dependencies section.

``` gradle
// use latest version instead version number in this example
compile 'com.gameanalytics.sdk:gameanalytics-android:3.2.4'
```

You can find the latest version of the Android library [here](https://github.com/GameAnalytics/GA-SDK-ANDROID).

&nbsp;

### proj.android-studio/app/jni/Android.mk
In the **[PROJECT_ROOT_FOLDER]/proj.android-studio/app/jni/Android.mk** add the following to **LOCAL_SRC_FILES** section.

``` mk
gameanalytics/GameAnalyticsJNI.cpp \
../../../Classes/GameAnalytics.cpp
```

Also add the following to the **LOCAL_C_INCLUDES** section.

``` mk
$(LOCAL_PATH)/gameanalytics
```

&nbsp;

## Orientation change configuration
If your game can change orientation then each time this happens it will **cause the activity to destroy** and be recreated. This will **create a new session** in the SDK. To avoid this it is **very important** to add the following line along with your activity entry in the **AndroidManifest.xml** file

```xml
android:configChanges="orientation|screenSize|keyboardHidden"
```

Here is an example of an activity entry inside the **AndroidManifest.xml**.  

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

&nbsp;

[**NEXT &nbsp;→**](Configure-XCode)