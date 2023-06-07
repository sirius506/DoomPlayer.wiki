Bluetooth support is available for DUALSHOCK4 and DualSense controllers, only.

# Paring

If Bluetooth USB dongle is found, below screen is shown and waits for user's choice or controller connection.

![sc000_LVGL](https://github.com/sirius506/DoomPlayer/assets/12758516/f237a410-dbde-44b7-88bf-52a5e2ef11cf)

If 'Yes' is selected, player keep trying to find wireless controller which is placed into pairing mode. Once the controller is found, player connect to it and establish bluetooth HID connection. You need to press 'Create + PS' button for three seconds to put the controller into pairing mode.

If 'Skip' is selected, the screen will be disappeared, but player will keep waiting for the bluetooth connection from the controller.

# Status Icons

When bluetooth HID connection has established, bluetooth icon and battery level indicator icons will be shown on the LCD screen.

![sc001_LVGL](https://github.com/sirius506/DoomPlayer/assets/12758516/7a93a844-4e2e-430c-b9d7-0a82c020b145)

# Disconnect button

On the Menu screen, Bluetooth button is shown on the screen while bluetooth HID connection is active. By pressing this button, you can disconnect the connection.

![sc002_LVGL](https://github.com/sirius506/DoomPlayer/assets/12758516/3f1182bd-712c-4921-8653-d92ee9d8fd7f)
