# Compiling for distribution (linux)
This article will guide one through the process of compiling the gas rig software for linux (tested ubuntu 32 bit). There will be no information about cross-compiling as this will be done on a VM.

Note: The gas rig software will run across platform (windows, macOs, linux)

##Update the source code

Run the below which the directory of where you store your source code

```bash
cd /home/electronics/development/qt/GasRig/
```

Then run the following to pull the new release
```bash
git pull
```

## Create build dir

Now we will create the build directory for the application
```bash
cd /home/electronics/development/qt/builds
mkdir GasRig
cd GasRig
```

## Build and make
Next we will make and build the application from the source for the current OS using Qt 5.9.0 (LTS version of qt at time of writing).
```bash
"/usr/local/Qt-5.9.0/bin/qmake" "/home/electronics/development/qt/GasRig/GasRig.pro" -r -spec linux-g++ CONFIG+=production

make -j4 -f Makefile
```

## Dynamically linked DLLs
For this [linuxdeployqt](Installing-Linuxdeployqt-Ubuntu) must be install! run the below
```bash
"/usr/local/Qt-5.9.0/bin/linuxdeployqt" "/home/electronics/development/qt/builds/GasRig/GasRig" -qmldir="/home/electronics/development/qt/GasRig/resources/views"
```
Linuxdeployqt seems to miss xcbglintegrations lib so we'll copy it manually
```bash
cp -r /usr/local/Qt-5.9.0/plugins/xcbglintegrations /home/electronics/development/qt/builds/GasRig/plugins/xcbglintegrations
```

## Test your new application
Run the below
```bash
./GasRig
```
**Remember the setting files will need updating for the PC**
