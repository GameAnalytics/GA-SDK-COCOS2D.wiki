Open and modify the .xcodeproj file inside **[PROJECT_ROOT_FOLDER]/proj.ios_mac/** with the following:

####For iOS:
- Add **libGameAnalytics.a** and **libsqlite3.tbd** to **Link Binary with Libraries**
- Add all **.cpp**, **.mm** and **.h** files from **Classes** and **proj.ios_mac/ios** to the project

####For Mac:
- Add all **.a** files inside the **mac** folder to **Link Binary with Libraries**
- Add all **.cpp** and **.h** files from **Classes** and **proj.ios_mac/mac** to the project

<br>
Now you are ready to write some code!

<br><br>
[**NEXT &nbsp;→**](Configure Visual Studio)