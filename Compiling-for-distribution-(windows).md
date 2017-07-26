# Compiling for distribution
This article will guide one through the process of compiling the gas rig software for windows 32 bit which is the OS that is used on the gas rig. For this example i'll be used the actual gas rig computer to compile the program so there will be no importation about cross-compiling here.

Note: The gas rig software will run across platform (windows, macOs, linux)

## Required
To following this article it is understood that the compiling PC has installed the follow
* Windows OS
* MinGW(5.3 tested) or MSVC (2015 tested)
* Qt with binaries for 5.9+

## Open terminal
Open MinGW terminal or git BASH which shall be used throughout the following.

## Update the source code
Run the below which the directory of where you store your source code
```bash
cd c:\Users\xray\Desktop\GasRig\GasRig
```
Then run the following to pull the new release
```bash
git pull
```

## Create build dir
Now we will create the build directory for the application
```bash
cd C:\Users\xray\Desktop\GasRig
mkdir build
cd build
```

## Make and build
Next we will make and build the application from the source for the current OS using Qt 5.9.1 (current stable release at the time of writing).
For MinGW
```bash
"c:\Qt\5.9.1\mingw53_32\bin\qmake.exe" "c:\development\qt\GasRig\GasRig.pro" -r -spec win32-g++ CONFIG+=production
REM "Compile the release"
mingw32-make -f Makefile.Release
```
For MSVC
```bash
"C:\Qt\5.9.1\msvc2015\bin\qmake.exe" "c:\development\qt\GasRig\GasRig.pro" -r -spec win32-g++ CONFIG+=production
C:\Program Files\CMake\bin\cmake.exe -f Makefile.Release
```


## Dynamically linked DLLs
Currently the application does not statically link the DLLs (in the future it will), so for now using the Qt tool windeploy to find the relevant DLLs and copy then to the build directory.
For MinGW
```bash
"c:\Qt\5.9.1\mingw53_32\bin\windeployqt" --qmldir "C:\development\qt\GasRig" "C:\development\qt\build-gasRig\release" --release --angle
```
For MSVC (include --pdb for debugging support)
```bash
"c:\Qt\5.9.1\msvc2015\bin\windeployqt" --qmldir "C:\development\qt\GasRig" "C:\development\qt\build-GasRig-Desktop_Qt_5_9_1_MSVC2015_32bit-Release\release" --release --angle

```

Some DLLs may be missing so try the below **if you run into any issues**
``` bash
copy c:\Qt\5.9.1\mingw53_32\bin\libwinpthread-1.dll C:\development\qt\build-gasRig\release\libwinpthread-1.dll
copy c:\Qt\5.9.1\mingw53_32\bin\Qt5OpenGL.dll C:\development\qt\build-gasRig\release\Qt5OpenGL.dll
copy c:\Qt\5.9.1\mingw53_32\bin\Qt5MultimediaQuick_p.dll C:\development\qt\build-gasRig\release\Qt5MultimediaQuick_p.dll
copy c:\Qt\5.9.1\mingw53_32\bin\Qt5Multimedia.dll C:\development\qt\build-gasRig\release\Qt5Multimedia.dll
copy c:\Qt\5.9.1\mingw53_32\bin\Qt5Concurrent.dll C:\development\qt\build-gasRig\release\Qt5Concurrent.dll
copy c:\Qt\5.9.1\mingw53_32\bin\Qt5DesignerComponents.dll C:\development\qt\build-gasRig\release\Qt5DesignerComponents.dll
copy c:\Qt\5.9.1\mingw53_32\bin\Qt5Designer.dll C:\development\qt\build-gasRig\release\Qt5Designer.dll
```

## Test your new application
Run the below
```
C:\Users\xray\Desktop\GasRig\build\release\GasRig.exe
```

**Remember the setting files will need updating for the PC**


