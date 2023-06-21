DUALSHOCK4 and DualSense controller can be used to control LVGL GUI and Doom Game.
It also supports features listed in below.

* Both USB and Bluetooth connections are supported.
* With USB connection, Music/Sound output through Headphone jack is supported. Sound output also generates vibration.
* Light bar and player LEDs changes its color and blightness while music is playing.
* While DOOM game mode, Light bar indicates DOOM guy's health status.

When USB audio output through DualSense is selected, Music and sound are played at 48KHz. Sampling rate conversion 48KHz to 44.1KHz is not supported. Thus, it sounds fast tempo.

When USB audio output through DUALSHOCK4 is selected, Music and sound are played at 32KHz. Sampling rate conversion is performed, but it simply drops the rate to two third (2/3). That is, 44.1K audio stream becomes 29.4K, but it is played at 32K speed, resulting as somewhat fast tempo.

For controler button operation, refer following tables.

## LVGL GUI

Buttons are mapped to keyboard input as shown below.

| Button | LVGL Key |
| ------ | -------- |
| Up | LV_KEY_UP |
| Down | LV_KEY_DOWN |
| Left | LV_KEY_PREV |
| Right | LV_KEY_NEXT |
| Circle | LV_KEY_ENTER |
| Square | LV_KEY_ENTER |
| Cross | LV_KEY_DEL |
| L1 | LV_KEY_LEFT |
| R1 | LV_KEY_RIGHT |

Right stick can be used in music player and sound player screen.

| Stick move | Music Player | Sound Player |
| ---------- | ------------ | ------------ |
| Up | shows list screen | Zoom up chart |
| Down | hide list screen | Zoom down chart |
| Right | N/A | scroll chart |
| Left | N/A | scroll cahrt |

Left stick controls volume and LCD brightness.

| Stick move | Effect| 
| ---------- | ------------ |
| Up | Increase volume |
| Down | Decrease volume|
| Right | Increase brightness |
| Left | Decrease brightness |

## DOOM

DualSense controller is treated as joystick device and buttons can be used
as show below table.

| Button | Function |
| ------ | -------- |
| Up | Move forward |
| Down | Move backward |
| Left | Turn left |
| Right | Turn right |
| Square | Fire |
| Circle | Use |
| L1 | Prev weapon |
| R1 | Next weapon |
| L2 | Strafe left |
| R2 | Strafe right |
| PS | Menu on/off |
| Create | Map on/off |

Left stick controls volume and LCD brightness.

| Stick move | Effect| 
| ---------- | ------------ |
| Up | Increase volume |
| Down | Decrease volume|
| Right | Increase brightness |
| Left | Decrease brightness |
