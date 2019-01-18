On macOS, depending on your configuration, the Docker image for MTGO (Magic Online) may not work properly.

Instead of using Docker and virtualization, you can try installing Wine directly in order to execute MTGO. The following instructions are inspired both by https://appdb.winehq.org/objectManager.php?sClass=version&iId=32007 and https://it.toolbox.com/blogs/jeffhoogland/howto-install-mtgo-on-ubuntu-linux-010718

## First installation

0. In a Terminal, using [Homebrew](https://brew.sh/), execute the following command:
```
brew install cabextract
```
1. Download and execute installer for "Wine Development" at https://dl.winehq.org/wine-builds/macosx/download.html
(note: if you have a multimonitor setup, use "Wine Staging" instead).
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
./winetricks corefonts dotnet462 ddr=gdi win7 gdiplus gdiplus=native
```
Follow the instructions, note that the installation of .Net can take some time.

5. Execute the following commands:
```
curl -o mtgo.exe http://mtgoclientdepot.onlinegaming.wizards.com/setup.exe
wine mtgo.exe
```

## MTGO execution

1. Launch "Wine Devel" application
2. In the opened Terminal, execute
```
wine mtgo.exe
```