Call this method to initialize using the **game key** and **secret key** for your game. 

- **C++**: `gameanalytics::cocos2d::GameAnalytics::initialize("[game key]", "[secret key]");`
- **JS**: `ga.GameAnalytics.initialize("[game key]", "[secret key]");`
- **Lua**: `ga.GameAnalytics:initialize("[game key]", "[secret key]")`


>:bulb:  
> Don't have any keys yet?<br>
> Head over [here](http://go.gameanalytics.com/signup) and register your game at the GameAnalytics website!

&nbsp;

### C++
Below is a common example of the code placed in the **AppDelegate** class.

``` c++  
#include "GameAnalytics.h"

bool AppDelegate::applicationDidFinishLaunching() {
    // ... other code from your project ...

    gameanalytics::cocos2d::GameAnalytics::setEnabledInfoLog(true);
    gameanalytics::cocos2d::GameAnalytics::setEnabledVerboseLog(true);
    
    gameanalytics::cocos2d::GameAnalytics::configureBuild("0.10");

    {
        std::vector<std::string> list;
        list.push_back("gems");
        list.push_back("gold");
        gameanalytics::cocos2d::GameAnalytics::configureAvailableResourceCurrencies(list);
    }

    {
        std::vector<std::string> list;
        list.push_back("boost");
        list.push_back("lives");
        gameanalytics::cocos2d::GameAnalytics::configureAvailableResourceItemTypes(list);
    }

    {
        std::vector<std::string> list;
        list.push_back("ninja");
        list.push_back("samurai");
        gameanalytics::cocos2d::GameAnalytics::configureAvailableCustomDimensions01(list);
    }

    {
        std::vector<std::string> list;
        list.push_back("whale");
        list.push_back("dolphin");
        gameanalytics::cocos2d::GameAnalytics::configureAvailableCustomDimensions02(list);
    }

    {
        std::vector<std::string> list;
        list.push_back("horde");
        list.push_back("alliance");
        gameanalytics::cocos2d::GameAnalytics::configureAvailableCustomDimensions03(list);
    }
    
    gameanalytics::cocos2d::GameAnalytics::initialize("[game key]", "[secret key]");

    return true;
}
```

### JS
Below is a common example of the code placed in **main.js**.

``` javascript
cc.game.onStart = function(){
    // ... other code from your project ...

    ga.GameAnalytics.setEnabledInfoLog(true);
    ga.GameAnalytics.setEnabledVerboseLog(true);

    ga.GameAnalytics.configureBuild("0.10");

    ga.GameAnalytics.configureAvailableResourceCurrencies(["gems", "gold"]);
    ga.GameAnalytics.configureAvailableResourceItemTypes(["boost", "gold"]);
    ga.GameAnalytics.configureAvailableCustomDimensions01(["ninja", "samurai"]);
    ga.GameAnalytics.configureAvailableCustomDimensions02(["whale", "dolphin"]);
    ga.GameAnalytics.configureAvailableCustomDimensions03(["horde", "alliance"]);

    ga.GameAnalytics.initialize([game key]", "[secret key]);
};
```

### Lua
Below is a common example of the code placed in **MyApp.lua**.

``` lua
require("ga_enums")

local MyApp = class("MyApp", cc.load("mvc").AppBase)

function MyApp:onCreate()
    -- ... other code from your project ...

    ga.GameAnalytics:setEnabledInfoLog(true)
    ga.GameAnalytics:setEnabledVerboseLog(true)

    ga.GameAnalytics:configureBuild("0.10")

    ga.GameAnalytics:configureAvailableResourceCurrencies({"gems", "gold"})
    ga.GameAnalytics:configureAvailableResourceItemTypes({"boost", "lives"})
    ga.GameAnalytics:configureAvailableCustomDimensions01({"ninja", "samurai"})
    ga.GameAnalytics:configureAvailableCustomDimensions02({"whale", "dolphin"})
    ga.GameAnalytics:configureAvailableCustomDimensions03({"horde", "alliance"})

    ga.GameAnalytics:initialize([game key]", "[secret key])
end
```

### Specific for Windows and Mac builds
When running on Windows and Mac platforms Cocos2D has no way to catch when the application exits, so to trigger the end session event add the **AppDelegate.applicationDidEnterBackground()** to **main.cpp** like this:

```c++
int main(int argc, char *argv[])
{
    AppDelegate app;
    int i = Application::getInstance()->run();
    app.applicationDidEnterBackground();
    return i;
}
```

and add **gameanalytics::GameAnalytics::onStop()** to **applicationDidEnterBackground()** in **AppDelegate.cpp** like this:

```c++
// ...other headers
#if (CC_TARGET_PLATFORM == CC_PLATFORM_MAC) || (CC_TARGET_PLATFORM == CC_PLATFORM_WIN32)
#include "cpp/GameAnalytics.h"
#endif

// ...other code

void AppDelegate::applicationDidEnterBackground() {
    // ...other code

#if (CC_TARGET_PLATFORM == CC_PLATFORM_MAC) || (CC_TARGET_PLATFORM == CC_PLATFORM_WIN32)
    gameanalytics::GameAnalytics::onStop();
#endif
}
```

&nbsp;

[**NEXT &nbsp;→**](About-Events)