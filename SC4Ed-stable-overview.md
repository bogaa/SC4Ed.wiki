### Stable editor overview

    Open a Super Castlevania US ROM from the File > Open dialog. (Other ROMs have very limited support)
    A ROM that is not expanded also has extra limitations.
  
    You can expand the ROM form the File > ExpandRom Dialog.
    Once the ROM is expanded you can save the file. Then when the editor is closed the ROM is saved to the disk.


***

**File Menu**

* Open
* Save/load (most levels can be backed up as a *.scl file)
* [ExpandROM](https://github.com/bogaa/SC4Ed/wiki/expandRom)
* Run [Emulator](https://github.com/bogaa/SC4Ed/wiki/emulator)
* Settings (explained at the bottom here)

***

**Editor Menu**
* [Palette](https://github.com/bogaa/SC4Ed/wiki/palette-editor) Editor
* [Tile](https://github.com/bogaa/SC4Ed/wiki/Tile-Editor) Editor
* [Block](https://github.com/bogaa/SC4Ed/wiki/Block-Editor) Editor 
* [Scene](https://github.com/bogaa/SC4Ed/wiki/Scene-Editor) Editor 
* [Event](https://github.com/bogaa/SC4Ed/wiki/Event-Editor) Editor
* [Properties](https://github.com/bogaa/SC4Ed/wiki/Property-Editor) Editor

***

**Special Key**

|Column 1|Column 2|
|------------------------|-----------------------------------------|
| **ESC**                |  _Exit Internal Emulator_ |
| **Page Up/Page Down**  |  _Browse Levels_ |
| **B**                  |  _Toggle Background_ |
| **D**                  |  _Toggle LevelInfo_ |                    
| **E**                  |  _Toggle TileMapNumberView_ |                              
| **T**                  |  _Toggle EventView_ |  
| **SPACE**              |  _repeat Last Action_ |                         
| **↑↓←→**               |  _MoveScene and change selected values_ |
| **Middle-Mouse-Button**|  _relocateEvent_ |

***

**Settings**

    There is a check-mark for last ROM at startup. This will load the last level 
    you been editing upon restart, but disables a function to record a Entrance. (Bug)
    (A work around is to un-mark and reload. Or switch up the ROM for a reload) 
    
    Beside this bug I never noticed other issues. The "Drop Offset" does 
    offset the item preview in the main window. You can use negative numbers.

![EditorSettings](https://github.com/bogaa/SC4Ed/assets/40161183/d4c393fb-a702-40e2-94ed-094904a4a05e)
