## Error Events

Used to track custom error events in the game. You can group the events by severity level and attach a message.

To add a custom error event call the following function:
- **C++**: `gameanalytics::cocos2d::GameAnalytics::addErrorEvent(gameanalytics::cocos2d::EGAErrorSeverity::Debug, "Something went bad in some of the smelly code!");`
- **JS**: `ga.GameAnalytics.addErrorEvent(ga.EGAErrorSeverity.Debug, "Something went bad in some of the smelly code!");`
- **Lua**: `ga.GameAnalytics:addErrorEvent(ga.EGAErrorSeverity.Debug, "Something went bad in some of the smelly code!")`

&nbsp;

Field         | Type     | Description    | Example
:------------ | :------- | :------------- | :-----------
severity      | enum     | Severity of error | gameanalytics::cocos2d::EGAErrorSeverity::Debug<br>gameanalytics::cocos2d::EGAErrorSeverity::Info<br> gameanalytics::cocos2d::EGAErrorSeverity::Warning<br>gameanalytics::cocos2d::EGAErrorSeverity::Error<br>gameanalytics::cocos2d::EGAErrorSeverity::Critical  
message       | string   | Error message (can be null) | "Error when entering level12"
 
&nbsp;

> :information_source:  
> For more information on the error event go [here](http://www.gameanalytics.com/docs/ga-data/).

&nbsp;

[**NEXT &nbsp;→**](Design-Event)