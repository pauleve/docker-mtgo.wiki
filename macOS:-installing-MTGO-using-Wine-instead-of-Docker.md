On macOS, depending on your configuration, the Docker image may not work properly.

Instead of using Docker and virtualization, you can try to install Wine directly to execute MTGO. The following instructions are inspired both by https://appdb.winehq.org/objectManager.php?sClass=version&iId=32007 and https://it.toolbox.com/blogs/jeffhoogland/howto-install-mtgo-on-ubuntu-linux-010718

0. Using [Homebrew](https://brew.sh/), execute the following commands:
```
brew install cabextract
```
1. Download and execute installer for "Wine Development" at https://dl.winehq.org/wine-builds/macosx/download.html.
2. Launch "Wine Devel" application, it will open a Terminal
3. Execute 
```
wine wineboot
```
you will be prompted for installing Mono and Gecko, choose Install in both cases.

4. Execute the following commands:
```
curl -O https://raw.githubusercontent.com/Winetricks/winetricks/master/src/winetricks
chmod +x winetricks
./winetricks corefonts dotnet461 ddr=gdi win7
```
Follow the instructions, note that the installation of .Net can take some time.

5. Execute the following commands:
```
curl -O http://mtgoclientdepot.onlinegaming.wizards.com/setup.exe
wine setup.exe
```