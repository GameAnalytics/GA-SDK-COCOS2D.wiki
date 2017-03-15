Almost every piece of this code is run using a dedicated low-priority serial thread queue to avoid UI lag or sudden performance spikes.

The queue will execute each task sequentially. If the SDK add several tasks to the queue then each will be executed in turn. A task could be adding an event or submitting all queued events.

Consider this example with 3 calls.

#### C++
``` c++
// Configure build version
gameanalytics::cocos2d::GameAnalytics::configureBuild("alpha 0.1.0");
// Initialize
gameanalytics::cocos2d::GameAnalytics::initialize("12341234123412341234123412341234", "1234123412341234123412341234123412341234");
// Add Design event
gameanalytics::cocos2d::GameAnalytics::addDesignEvent("Some:Event");
``` 

#### JS
``` javascript
// Configure build version
ga.GameAnalytics.configureBuild("alpha 0.1.0");
// Initialize
ga.GameAnalytics.initialize("12341234123412341234123412341234", "1234123412341234123412341234123412341234");
// Add Design event
ga.GameAnalytics.addDesignEvent("Some:Event");
```

#### Lua
``` lua
-- Configure build version
ga.GameAnalytics:configureBuild("alpha 0.1.0")
-- Initialize
ga.GameAnalytics:initialize("12341234123412341234123412341234", "1234123412341234123412341234123412341234")
-- Add Design event
ga.GameAnalytics:addDesignEvent("Some:Event")
```

The configureBuild is required to be called **before initialize** is completely finished. The design event call is required **after initialize** is finished. The queuing will make sure that each task is completely finished before proceeding to the next one.

&nbsp;

[**NEXT &nbsp;→**](There-is-more!)
