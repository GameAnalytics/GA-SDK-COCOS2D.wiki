During the game it is possible to set information about your users that will then be annotated to all other events.

* gender
* Facebook ID
* birthyear (age)

> :information_source:<br>
> These user values will persist cross session/game-launch.<br>
> Set them to nil to reset.

<br>
Set gender.

- **C++**: `gameanalytics::cocos2d::GameAnalytics::setGender(gameanalytics::cocos2d::EGAGender::Female);`
- **JS**: `ga.GameAnalytics.setGender(ga.EGAGender.Female);`
- **Lua**: `ga.GameAnalytics:setGender(ga.EGAGender.Female)`

Set birthyear.

- **C++**: `gameanalytics::cocos2d::GameAnalytics::setBirthYear(1980);`
- **JS**: `ga.GameAnalytics.setBirthYear(1980);`
- **Lua**: `ga.GameAnalytics:setBirthYear(1980)`

Set Facebook ID.

- **C++**: `gameanalytics::cocos2d::GameAnalytics:setFacebookId("123456789012345");`
- **JS**: `ga.GameAnalytics.setFacebookId("123456789012345");`
- **Lua**: `ga.GameAnalytics:setFacebookId("123456789012345")`

<br>

Field        | Type     | Description | Example 
:------------| :------- | :------------- | :---------
gender       | string   | Gender of player. | gameanalytics::cocos2d::EGAGender::Female,  gameanalytics::cocos2d::EGAGender::Male
birthYear    | integer   | The year the player was born. | 1980
facebookId   | string   | Facebook Id of the player. | 123456789012345

<!--
<br>
> :information_source:  
> Read more about user information [here](www.gameanalytics.com)
-->
<br><br>
[**NEXT &nbsp;→**](Debugging)