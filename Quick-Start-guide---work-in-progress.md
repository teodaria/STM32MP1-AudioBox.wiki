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


