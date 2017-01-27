###tizen-manifest.xml

Add the following privileges to the manifest file:
- http://tizen.org/privilege/internet
- http://tizen.org/privilege/network.get

###Tizen
- Add all **.a** files under **proj.tizen/libs** as linker input under additional dependencies for both Emulator, Debug and Release configurations
- Add all **.cpp** and **.h** files from **Classes** to the project

<br><br>
[**NEXT &nbsp;→**](Using the SDK)