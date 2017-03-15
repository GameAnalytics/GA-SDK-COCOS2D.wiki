Open and modify the .xcodeproj file inside **[PROJECT_ROOT_FOLDER]/proj.ios_mac/** with the following changes depending on platform being targetted.

#### iOS
- Add **libGameAnalytics.a** and **libsqlite3.tbd** to **Link Binary with Libraries**
- Add all **.cpp**, **.mm** and **.h** files from **Classes** and **proj.ios_mac/ios** to the project

#### OS X
- Add all **.a** files inside the **mac** folder to **Link Binary with Libraries**
- Add all **.cpp** and **.h** files from **Classes** and **proj.ios_mac/mac** to the project
- Link to the following frameworks:
  - CoreFoundation
  - Foundation
  - CoreServices

&nbsp;

[**NEXT &nbsp;→**](Configure-Visual-Studio)