Call this method to initialize using the **game key** and **game secret** for your game. 

``` c++
// Initialize
gameanalytics::GameAnalytics::initialize("[game key]", "[secret key]");
``` 

>:bulb:  
> Don't have any keys yet?<br>
> Head over [here](http://go.gameanalytics.com/signup) and register your game at the GameAnalytics website!

<br>
Below is common example of the code placed in the **AppDelegate** class.

``` c++  
#include "GameAnalytics.h"

bool AppDelegate::applicationDidFinishLaunching() {
    // ... other code from your project ...

    gameanalytics::GameAnalytics::setEnabledInfoLog(true);
    gameanalytics::GameAnalytics::setEnabledVerboseLog(true);
    
    gameanalytics::GameAnalytics::configureBuild("0.10");
    
    {
        std::vector<std::string> list;
        list.push_back("gems");
        list.push_back("gold");
        gameanalytics::GameAnalytics::configureAvailableResourceCurrencies(list);
    }
    {
        std::vector<std::string> list;
        list.push_back("boost");
        list.push_back("lives");
        gameanalytics::GameAnalytics::configureAvailableResourceItemTypes(list);
    }
    {
        std::vector<std::string> list;
        list.push_back("ninja");
        list.push_back("samurai");
        gameanalytics::GameAnalytics::configureAvailableCustomDimensions01(list);
    }
    {
        std::vector<std::string> list;
        list.push_back("whale");
        list.push_back("dolphin");
        gameanalytics::GameAnalytics::configureAvailableCustomDimensions02(list);
    }
    {
        std::vector<std::string> list;
        list.push_back("horde");
        list.push_back("alliance");
        gameanalytics::GameAnalytics::configureAvailableCustomDimensions03(list);
    }
    
    gameanalytics::GameAnalytics::initialize("c6cfc80ff69d1e7316bf1e0c8194eda6", "e0ae4809f70e2fa96916c7060f417ae53895f18d");

    return true;
}
```

<br><br>
[**NEXT &nbsp;→**](About Events)