Welcome to the DoomPlayer wiki!

DoomPlayer is DOOM music, sound and game player for STM32H7B3I-DK and STM32F769I-DISCO board. It runs on top of FreeRTOS and based on LVGL GUI.

This software uses following open source softwares.

* [STM32CubeH7 v1.11.0](https://github.com/STMicroelectronics/STM32CubeH7/releases/tag/v1.11.0) (include FreeRTOS)
* [LVGL v8.3.5](https://github.com/lvgl/lvgl/tree/v8.3.5)
* [dr_flac](https://github.com/mackron/dr_libs)
* [Fusion](https://github.com/xioTechnologies/Fusion)
* [FatFs](http://elm-chan.org/fsw/ff/00index_e.html)
* [BTstack](https://github.com/bluekitchen/btstack)

USB Host stack is based on STM32 USB Host Library, but modified to support HID and AUDIO class at same time. Bluetooth class support is based on BTstack's implementation.