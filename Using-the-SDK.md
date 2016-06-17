Now we should be ready for adding code to activate the SDK! 

1. configuration
2. initialization
3. adding events or changing dimensions

The **configuration** and **initialization** steps should be called inside the **applicationDidFinishLaunching** method of the AppDelegate (AppDelegate.cpp). 

<br>
Once step 1 & 2 is done you can add events at different parts of the game code where some relevant action is happening.

<br>
Remember to import the GameAnalytics package whenever you need to call the SDK.
``` c++
#include "GameAnalytics.h";
```

<br><br>
[**NEXT &nbsp;→**](Configuration)