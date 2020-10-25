Those are the steps to quickly start with the MP1-AudioBox project:

**Prerequisites**
* Linux PC. Developed and tested using Ubuntu 18.04.5 LTS.
* 16Gb SD-Card
* [STM32MP157C-DK2](https://www.st.com/en/evaluation-tools/stm32mp157c-dk2.html) development kit
* [MP1-AudioBox](https://github.com/teodaria/audio_hw_if) board

**Hardware setup**
* Remove the LCD
* Modify the solder bridges on the [STM32MP157C-DK2](https://www.st.com/en/evaluation-tools/stm32mp157c-dk2.html) development kit to disconnect the onboard codec and route the SAI signals to the 40 pins connector:
    * Open: SB1, SB2, SB3, SB4
    * Close: SB13, SB14, SB15, SB16
* Plug the MP1-Audiobox add-on board
* Re-connect the LCD (if you want to use it)

**Software setup and distribution build**
* Download all the layers using git repo:
```
repo init -u https://github.com/teodaria/MP1-audiobox-manifest.git
repo sync
```
* Source the openembedded script: 
```
. ./openembedded-core/oe-init-build-env
```
* Add the following modification in the build/conf/local.conf file to enable the right BSP and distribution:
```
MACHINE ??= "stm32mp1"
DISTRO ?= "audiobox-distro"
```
* Add the layers in build/conf/bblayers.conf:
```
BBLAYERS ?= " \
  /home/matteo/MP1_Audio_Box/AUDIOBOX_build/layers/openembedded-core/meta \
  /home/matteo/MP1_Audio_Box/AUDIOBOX_build/layers/meta-st/meta-st-stm32mp \
  /home/matteo/MP1_Audio_Box/AUDIOBOX_build/layers/meta-audiobox-kernel \
  /home/matteo/MP1_Audio_Box/AUDIOBOX_build/layers/meta-audiobox-distro \
  /home/matteo/MP1_Audio_Box/AUDIOBOX_build/layers/meta-openembedded/meta-python \
  /home/matteo/MP1_Audio_Box/AUDIOBOX_build/layers/meta-openembedded/meta-oe \
  /home/matteo/MP1_Audio_Box/AUDIOBOX_build/layers/meta-openembedded/meta-xfce \
  /home/matteo/MP1_Audio_Box/AUDIOBOX_build/layers/meta-openembedded/meta-networking \
  /home/matteo/MP1_Audio_Box/AUDIOBOX_build/layers/meta-openembedded/meta-gnome \
  /home/matteo/MP1_Audio_Box/AUDIOBOX_build/layers/meta-musicians \
  /home/matteo/MP1_Audio_Box/AUDIOBOX_build/layers/meta-openembedded/meta-multimedia \
  /home/matteo/MP1_Audio_Box/AUDIOBOX_build/layers/meta-qt5 \
  "
```
* Build the image:
```
bitbake audiobox-image
```
* Create the SD-Card image: launch the script you find in `build/tmp-glibc/deploy/images/stm32mp1/scripts`:
```
./create_sdcard_from_flashlayout.sh ../flashlayout_audiobox-image/trusted/FlashLayout_sdcard_stm32mp157c-dk2-trusted.tsv
```
Then follow the instructions for flashing the SD-CARD

**First run**

To start using the system, insert the SD-CARD in the slot and power the board using the dedicated USB-C connector. 

One effective way to work with the system is using SSH with X forwarding. 
One of the way to enable this would be:
* Connect the STM32MP157C-DK2 to your development PC with both:
  * micro-USB connector to the ST-Link USB port
  * Ethernet cable connecting the development PC with STM32MP157C-DK2
* setup a static address on the PC (192.168.0.1 for example)
* Connect to the STM32MP1 target using the serial connection (for example, using minicom)
```
minicom -D /dev/ttyACM0
```
* setup a static address for the STM32MP1 target on the same subnet of your PC: type in the minicom terminal
```
ifconfig eth0 192.168.0.100 netmask 255.255.255.0 up
```
* you can now connect to the STM32MP1 target using SSH from your PC:
```
ssh root@192.168.0.100 -X
```
**Audio application example**

* Start the jack daemon:
```
jackd -d alsa -C hw:0,1 -P hw:0,0 -p 128 &
```
* Open the audio application of your choice, for example guitarix or calf
* Plug your instrument and start play

Be aware that, in general, there may be limits in the amount of effects you can chain and use due to the computation capabilities of an embedded system. The experience respect to adopting a standard PC can be limited.  










