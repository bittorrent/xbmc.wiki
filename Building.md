# All platforms Initialize the Git Submodules
* `git submodule init --recursive`
* `git submodule update --recursive`

# Windows

## Antivirus / Windows Defender
* Disable it

## Build Notes

These notes contains additions/corrections/hints, so read through them before diving in to
the original Kodi build document for windows:  http://kodi.wiki/view/HOW-TO:Compile_Kodi_for_Windows

### AFTER installing the prerequisites, but BEFORE you build
Make sure that Python27 is not in your system PATH environment variable! At different times it has
caused me problems. It's possible that it is OK if it is in your PATH when it is the 32bit version of Python27.

### Jenkins windows build slaves
* ssh keys for git
  * The user who is logged in to the build slave when jenkins connects to it must have their ssh key created and uploaded to github as part of the jenkins-mobile user's credentials
 
The signing stages of the Windows build require:
* Python36 to be installed and in your PATH
  * python 3.6 is installed in the user's local app data path. It is not installed for use by the whole system. This means that the user who is logged in when jenkins connects to the machine must have been the user that installed python 3.6
* curl to be installed and in your PATH

### NSIS Plugins ###
* Both NSIS and NSIS/Plugins need to be added to your PATH.
* Check the `/xbmc/project/Win32BuildSetup/genNsisInstaller.nsi` file for the NSIS dependency requirements.
* Install the plugins to the NSIS plugins dir inside the NSIS install locatiion.

#### NSIS Firewall Plugin Instructions ####
Install the NSIS Firewall plugin v1.2: http://wiz0u.free.fr/prog/nsisFirewall/ <br>
Unzip it to a temp dir, and from there: <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cp bin/nsisFirewall.dll /c/Program\ Files\ (x86)/NSIS/Plugins/x86-ansi/`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cp bin/nsisFirewallW.dll /c/Program\ Files\ (x86)/NSIS/Plugins/x86-unicode/nsisFirewall.dll`<br>
Note the file name change in the second copy.

#### NSIS LogEx Plugin ####
- Install per this: [NSIS LogEx Plugin Documentation and Download](http://nsis.sourceforge.net/LogEx_plug-in)


### Build Hints ###
- It's a very good idea to have a wired connection for downloading all of the dependencies.
- All of the build commands are issued in PowerShell 

### Building ###
1. Getting the dependencies<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cd .\project\BuildDependencies`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`.\DownloadBuildDeps.bat`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`.\DownloadMingwBuildEnv.bat`<br>

Look at stdout for Segmentation Fault - Core Dumped messages.<br>
If you see them, start over :-/

2. Building the dependencies<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Cd to the root xbmc dir` (e.g. C:/Users/jjoyce/git/xbmc)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`.\tools\buildsteps\win32\make-mingwlibs.bat`<br>

3. Build the app<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;cd project\Win32BuildSetup
For a full build of the mingwlibs and everything...<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`.\BuildSetup.bat`
or, for an incremental build of the addons and other things...<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`.\BuildSetup.bat noclean nomingwlibs`

## Including the BitTorrent.exe and Bonjour with the Play installer
### Bonjour64.msi
On windows, we need to install Bonjour to allow for client port discovery.
1. Copy [Bonjour64.msi](https://s3.amazonaws.com/bt-play/media_server/0.0.1/win32/dependencies/Bonjour64.msi) to the root of the Project
2. Build

When the installer runs, Bonjour will be installed and launched.

### BitTorrent.exe
Lavasoft requires a single installer from us to install both Play and BiTtorrent.
1. Copy [BitTorrent.exe installer](https://s3.amazonaws.com/bt-play/media_server/0.0.1/win32/dependencies/BitTorrent.txt) to the root of the project
2. Build

When the resulting installer runs, it will:
1. Install Play (which includes installing the BitTorrent.exe installer at the root of the installation)
2. Install BitTorrent silently and launch it

***

# Mac OS X

## All Versions
* Do NOT run the dependency build make command with more than one cpu core specified i.e. `-j 4`.
* Install [brew](https://brew.sh/)
* `brew install p7zip wget`
* Release/Debug `./configure --host=x86_64-apple-darwin --enable-debug=<yes|no>`

# macOS Sierra (10.12.6)
## Build Notes
1. Download and install Xcode 8.3.3 from [here](https://developer.apple.com/download/more/).
2. Download and install Xcode CLT 8.3 from [here](https://developer.apple.com/download/more/).
3. Download and install a Java JDK from [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk9-downloads-3848520.html).
4. Download [cmake 3.9.4](https://cmake.org/files/v3.9/cmake-3.9.4.tar.gz).<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i. `mkdir -p /Users/Shared/xbmc-depends/tarballs`.<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii. `cp <downloadedtarball> /Users/Shared/xbmc-depends/tarballs`.
5. Remove the native Python install from your path. XBMC uses an internal build of Python.
6. Follow the directions listed [here](https://github.com/xbmc/xbmc/blob/master/docs/README.osx.md). Compiling Kodi via the command line.

* If you've already installed a newer version of Xcode or the command line tools you'll need to either replace Xcode.app in your /Applications folder or use `xcode-select` to change your developer working directory.

* This build does not like having anything in $PATH that has a space in it.

## Branding Notes
### Application Name
* `<buildroot>/version.txt` Contains the app name and other generic information.
* The DMG builder(`<buildroot>/tools/darwin/packaging/osx/dmgmaker.pl`) needs to be modified to contain the same name in `version.txt`.
### Icons
* Assets are located in `<buildroot>/tools/darwin/packaging/media/osx`.
* DMG icons and arrangement TBD... Kodi did something dumb.