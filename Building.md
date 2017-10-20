# Windows

***

# macOS Sierra (10.12.6)
## Build Notes
1. Download and install Xcode 8.3.3 from [here](https://developer.apple.com/download/more/).
2. Download and install Xcode CLT 8.3 from [here](https://developer.apple.com/download/more/).
3. Download and install a Java JDK from [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk9-downloads-3848520.html).
4. Download [cmake 3.9.4](https://cmake.org/files/v3.9/cmake-3.9.4.tar.gz).<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i. `mkdir -p /Users/Shared/xbmc-depends/tarballs`.<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii. `cp <downloadedtarball> /Users/Shared/xbmc-depends/tarballs`.
5. Follow the directions listed [here](https://github.com/xbmc/xbmc/blob/master/docs/README.osx.md). Compiling Kodi via the command line.

* If you've already installed a newer version of Xcode or the command line tools you'll need to either replace Xcode.app in your /Applications folder or use xcode-switch to change your developer working directory.

## Branding Notes
### Application Name
* `<buildroot>/version.txt` Contains the app name and other generic information.
* The DMG builder(`<buildroot>/tools/darwin/packaging/osx/dmgmaker.pl`) needs to be modified to contain the same name in `version.txt`.
### Icons
* Assets are located in `<buildroot>/tools/darwin/packaging/media/osx`.
* DMG icons and arrangement TBD... Kodi did something dumb.