This quick start guide is a work in progress.

Those are the steps to quickly start with the AudioBox project:

- Prerequisites:
  * Linux PC. Developed and tested using Ubuntu 18.04.5 LTS.
  * 16Gb SD-Card
  * [STM32MP157C-DK2](https://www.st.com/en/evaluation-tools/stm32mp157c-dk2.html) development kit
  * [MP1-AudioBox addon](https://github.com/teodaria/audio_hw_if).

- Hardware modifications on the [STM32MP157C-DK2](https://www.st.com/en/evaluation-tools/stm32mp157c-dk2.html) development kit
  * Remove the display (if present)
  * Change the solder bridges on the [STM32MP157C-DK2](https://www.st.com/en/evaluation-tools/stm32mp157c-dk2.html) development kit to disconnect the onboard codec and route the SAI signals to the 40 pins connector:
    * XX TODO list all of them
  * Mount the display

- Download all the layers using git repo:
```
repo init -u https://github.com/teodaria/MP1-audiobox-manifest.git`
repo sync
```

- Source the oe script: 

```
. ./openembedded-core/oe-init-build-env
```

- Add the following modification in the build/conf/local.conf file:
```
MACHINE ??= "stm32mp1"
DISTRO ?= "audiobox-distro"
```

- Add the layers in build/conf/bblayers.conf:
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

- Build the image:
```
bitbake audiobox-image
```

- Create the SD-Card launching the script you find in `build/tmp-glibc/deploy/images/stm32mp1/scripts`:
```
./create_sdcard_from_flashlayout.sh ../flashlayout_audiobox-image/trusted/FlashLayout_sdcard_stm32mp157c-dk2-trusted.tsv
```
Then follow the instructions for flashing the SD-CARD

- Insert the SD-CARD in the and power the board




