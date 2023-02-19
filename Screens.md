# Start screen
When powered on, SD card and SPI flash contents are checked to see if necessary images are prepared.

![initial_LVGL](https://user-images.githubusercontent.com/12758516/219273563-198b2460-797b-4026-b6d0-2897d0a2ef74.jpg)

After successful verification, game selection screen is shown. Press green button to select a game written on the SPI flash. Or, select one of games available on the SD card shown as orange button.

![startup_LVGL](https://user-images.githubusercontent.com/12758516/218339900-31bd464d-3fbf-48eb-a38c-15aa8c6d7b69.jpg)

# Game copy screen
When orange colored SD card game has selected, necessary WAD file and configuration files are copied onto the SPI flash.

![copy_confirm](https://user-images.githubusercontent.com/12758516/219274478-3615d839-656e-4e18-8c53-1cf550cb52ff.jpg)
![erase_progress](https://user-images.githubusercontent.com/12758516/219274557-700e2ff5-7f62-452e-9bc7-f850f3195696.jpg)
![copy_progress](https://user-images.githubusercontent.com/12758516/219274602-5828cf5e-dabf-4eb9-bfe9-9d4ef47db886.jpg)
![reboot_confirm](https://user-images.githubusercontent.com/12758516/219274634-015e44ac-1075-4217-beae-41a116ce4c58.jpg)
# Menu screen
When Flash game is selected, menu screen is shown on the LCD.

![menu_LVGL](https://user-images.githubusercontent.com/12758516/218339982-d36f2d6b-ed95-4149-bb96-800492e0d5e5.jpg)

If DualSense controller is connected to the DISCO board, Audio select button is shown as above picture -- I2S output (audio jack on the boar) or USB audio output (audio jack on the DualSense) is selectable. When DualSense is not connected, it is assumed to use I2S audio jack on the board.

When USB audio output is selected, 44.1KHz music data is played at 48KHz sampling, because that's the only sampling rate supported by DualSense. So, music sounds faster.

Note that audio output selection is available only first time you visited the Menu screen.

# Music player
Music player is based on LVGL's [Music player demo](https://github.com/lvgl/lvgl/tree/master/demos/music)
You can play/pause the music and change to next/previous title. Progress bar shows current position, but seek is not supported.

You can go back to menu screen by pressing HOME button even while music is being played.

![music_LVGL](https://user-images.githubusercontent.com/12758516/218339999-62f67c08-b343-4a72-9c57-33ed63e5c785.jpg)

Music tile and artist name is obtained from FLAC file. If title/artist name is long and does't fit its display space, the text will be horizontally scrolled.

![mlist_LVGL](https://user-images.githubusercontent.com/12758516/218352616-9e09ac33-a6dc-4c89-8556-dd62db4eef01.jpg)

# Sound player
Sound player shows available SFX sounds in the game. You can freely select the sound from the list, and its wave form is shown on the LCD.

![sound_LVGL](https://user-images.githubusercontent.com/12758516/218340140-58879f46-37b1-4568-a8f7-49c40dc77419.jpg)

# DualSense demo

This simple demo shows your operation of buttons and sticks of the DualSense.

![dual_LVGL](https://user-images.githubusercontent.com/12758516/218352569-a4860c36-be96-4891-bb75-921c8f5a769b.jpg)

# DOOM Game

Starts selected DOOM game. When quit from the game, system always restarts.

![ULTIDOOM](https://user-images.githubusercontent.com/12758516/219933544-62eff815-bce8-4b5e-b5d7-45c2ee7fd20a.jpg)

![sc000_DOOM](https://user-images.githubusercontent.com/12758516/219933290-14dd3c8d-68b3-461a-a64f-744587703896.jpg)
![enemy_DOOM](https://user-images.githubusercontent.com/12758516/219933218-22ff42df-c54a-4f2e-b2bd-c0e85614c632.jpg)

While game is active, touching center of the screen will bring up _cheat code button_.

![cheatbutton_DOOM](https://user-images.githubusercontent.com/12758516/219933226-064828ea-6925-4823-b3d4-ef24d630e6e1.jpg)

Similarly, long touch brings up _keyboard_ to enter [cheat code]
(https://doom.fandom.com/wiki/Doom_Cheat_Codes).

![cheatkbd_DOOM](https://user-images.githubusercontent.com/12758516/219933229-0f779f8a-9e6b-47b9-aecf-9656f8fbb726.jpg)

![menu_doom](https://user-images.githubusercontent.com/12758516/219933239-c6c0672d-9c43-43b6-be62-73abf959c4aa.jpg)

![finished_DOOM](https://user-images.githubusercontent.com/12758516/219933248-0f8effb7-8af5-41a0-9f77-c49f2a3cb815.jpg)

![enddom_LVGL](https://user-images.githubusercontent.com/12758516/219933256-f90831aa-2682-4775-b108-8feedc926605.jpg)


