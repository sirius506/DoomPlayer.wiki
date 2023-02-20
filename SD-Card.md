## SD Card

SD card directory structure is shown in below. Screen and savegames directories are created automatically. 

        +- GameData -+-  All game config and WAD files are stored
        |            |
        |            +-  doom1-music    DOOM1 FLAC music files
        |            |
        |            +-  doom2-music  DOOM2 FLAC music files
        |            |
        |            +-  tnt-music    TNT FLC music files
        |
        + Screen -- Screen capture files are stored
        |
        + savegames -- Saved doom game data

To start DoomPlayer, GameData directory must be prepared with necessary files, otherwise error message will be shown on the LCD. Further detail is described in latter.

Screen and savegames directory is created automatically when necessary.

## GameData
GameData directory must contain following files.

* Config files and imagae files found at [hear](https://github.com/sirius506/DoomPlayer/tree/main/GameData).
* doom1-music directory. Download FLAC format music pack from [hear](http://sc55.duke4.net/games.php#doom) and name that directory as 'doom1-music'.
* doom2-music directory. Download FLAC format music pack from [hear](http://sc55.duke4.net/games.php#doom2) and name that directory as 'doom2-music'.
* tnt-music directory. Download FLAC format music pack from [hear](http://sc55.duke4.net/games.php#doomtnt) and name that directory as 'tnt-music'.
* Doom WAD file(s)

You need to obtain at least one WAD file by yourself. DOOM1.WAD is known as shareware version and can be download through [this page](https://doomwiki.org/wiki/DOOM1.WAD).

Currently, DoomPlayer supports following WAD files.

|Filename | Length | CRC32 | version |
|---------|--------|-------|---------|
|DOOM.WAD | 11159840 | 0x723e60f9 |  DOOM Version 1.9 |
|DOOM.WAD | 12408292 | 0xbf0eaac0 | The Ultimate DOOM, Version 1.9ud |
|DOOM1.WAD | 4196020 | 0x162b696a | DOOM Shareware, Version 1.9 |
|DOOM2.WAD | 14604584 | 0xec8725db | DOOM 2: Hell on Earth |
|PLUTONIA.WAD |17420824| 0x48d1453c |Plutonia Experiment, Version 1.9|
|TNT.WAD | 18195736 | 0x903dcc27 | TNT - Evilution, Version 1.9 |
|TNT.WAD | 18654796 | 0xd4bb05c0 | TNT - Evilution, id Anthology|

## Screen

JPEG format Screen shot image files are saved under this directory. Note that file time stamp is not supported and file sequence number restarts from zero whenever system is restarted.
