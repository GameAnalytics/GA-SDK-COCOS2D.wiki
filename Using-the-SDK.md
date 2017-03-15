Now we should be ready for adding code to activate the SDK!  
There are 3 phases the SDK will go through.  

1. configuration
2. initialization
3. adding events or changing dimensions


&nbsp;

**Configuration** calls configure settings for the SDK and some will **not** be able to be altered after initialize has been called.    

**Initialize** call will start the SDK and activate the first session.  

The **configuration** and **initialization** steps should be called inside the **applicationDidFinishLaunching** method of the Cocos2D class AppDelegate (AppDelegate.cpp). 

Once step 1 & 2 is done you can add events at different parts of the game code where some relevant action is happening.

### C++
Remember to import the GameAnalytics header file whenever you need to call the SDK.
``` c++
#include "GameAnalytics.h";
```

### JS
Nothing you need to include whenever you need to call the SDK from JavaScript.

### Lua
Remember to add this line to the lua scripts whenever you need to call the SDK.
``` lua
require("ga_enums")
```

&nbsp;

[**NEXT &nbsp;→**](Configuration)