Welcome to the docker-mtgo wiki!
## How to play Magic Online (MTGO) on Linux and macOS

### Using Docker
Advantage: no need to install and configure wine environment<br>
Disadvantage: no sound, and can be buggy on macOS (e.g., https://github.com/pauleve/docker-mtgo/issues/17)

See https://github.com/pauleve/docker-mtgo/blob/master/README.md for instructions

### Using Wine
Advantage: better performance and less bugs on macOS
Disadvantage: can be tricky and break over time

Follow instructions at
* https://github.com/pauleve/docker-mtgo/wiki/macOS:-installing-MTGO-using-Wine for macOS
*  https://appdb.winehq.org/objectManager.php?sClass=version&iId=32007 and https://it.toolbox.com/blogs/jeffhoogland/howto-install-mtgo-on-ubuntu-linux-010718 for Linux

## Troubleshooting

* Nothing shows up and there is an error message like this:
```
005f:err:combase:RoGetActivationFactory Failed to find library for L"Windows.Foundation.Diagnostics.AsyncCausalityTracer"
```
Solution: either use wine-staging 5.5, or execute the following lines:
```
curl -fOL https://raw.githubusercontent.com/pauleve/docker-mtgo/master/extra/mtgo-no-startupsound.sh
bash mtgo-no-startupsound.sh
```
(see https://github.com/pauleve/docker-mtgo/issues/79)

* MTGO crashes with the backtrace mentioning `PullPin_Disconnect+0x34() in quartz `

Until the bug is fixed (https://bugs.winehq.org/show_bug.cgi?id=48852), try the following:
```
curl -fOL https://github.com/pauleve/docker-mtgo/raw/master/extra/PAUSE.wav
curl -fOL https://github.com/pauleve/docker-mtgo/raw/master/extra/mtgo-replace-sounds.sh
bash mtgo-replace-sounds.sh PAUSE.wav
```