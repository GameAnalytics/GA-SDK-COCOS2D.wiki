##Error Events

Used to track custom error events in the game. You can group the events by severity level and attach a message.

To add a custom error event call the following function:
``` c++
gameanalytics::GameAnalytics::addErrorEvent(gameanalytics::EGAErrorSeverity::Debug, "Something went bad in some of the smelly code!");
```
<br>

Field         | Type     | Description    | Example
:------------ | :------- | :------------- | :-----------
severity      | enum     | Severity of error | gameanalytics::EGAErrorSeverity::Debug<br>gameanalytics::EGAErrorSeverity::Info<br> gameanalytics::EGAErrorSeverity::Warning<br>gameanalytics::EGAErrorSeverity::Error<br>gameanalytics::EGAErrorSeverity::Critical  
message       | string   | Error message (can be null) | "Error when entering level12"
 
<br>
> :information_source:  
> For more information on the error event go [here](http://www.gameanalytics.com/docs/ga-data/).

<br><br>
[**NEXT &nbsp;→**](Design Event)