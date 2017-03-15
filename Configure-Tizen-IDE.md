### tizen-manifest.xml

Add the following privileges to the manifest file:
- http://tizen.org/privilege/internet
- http://tizen.org/privilege/network.get

### Tizen
- Add **proj.tizen/libs** as library path under "path and symbols" (found under C/C++ General)
- Add all **.a** files under **proj.tizen/libs** as libraires under "path and symbols" (found under C/C++ General) for both Emulator, Debug and Release configurations
- Add all **.cpp** and **.h** files from **Classes** to the project

&nbsp;

[**NEXT &nbsp;→**](Configure-Linux)