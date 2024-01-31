## The properties menu has a bad bug. When you open it twice and save the ROM after. All the values will be set wrong and the ROM will crash.
## The workaround is to make backup ROMs what you should do anyway. If you like to set it back to initial values I made a [patch](https://www.dropbox.com/s/effwb2ehb5kg899/DoublePropertyFix.ips?dl=0) for it. 

***

## Player Box 
    
    Setting some property of the player.  (Selfexplaining)

## Exit Box (Event ID 15)

    In the Event Editor you find/select a subID of EventID15 then select the same 
    subID in the Properties menu.
    Select the "Type" of exit you like to use for the exit.
    Set "cmpValue" of the position where the exit should trigger.
    Choose "Exit Num" of the exit in the Transition box you like to use.

## Level Transition Box

    Make sure you got the "Exit Num" of the event in the Exit-Box to match. 
    Then select the Stage and Entrance you like to go to.

## Entrances Box 

The "Record" button is used along the [Internal Emulator](https://github.com/bogaa/SC4Ed/wiki/emulator). Entrance Recording is explained there.
The values are explained in the picture bellow. The ode numbered entrances should be on the opposition side of the even once. Since
the events (spawns) start loading from the opposite side of the list.

    Tip: The internal emulator always starts the current level with entrance 0. 
    If you like to test a other entrance, set the "Death Entrance" to the
    entrance number you like to test! Then run the emulator and die
    to spawn at the entrance you like to go. 

![ExitExplained](https://github.com/bogaa/SC4Ed/assets/40161183/8c21c712-efe0-4104-88d4-062ba94f08d1)


***

## Level Box
| Set level property | What it is for|
|---------------------|---------------------------------------------------------------------------------------|
| Timer | Set current level time |
| Level Type | Set current scene size and functionality. Browse levels to see the types. Here some example. |
| Type 9 | 16x1 Left to right scene very commonly used. |
| Type 2 | 16x4 Here we will have free camera scrolling. |
| Type 5 | This is a mode7 scene and it will break your ROM when you change a common level to this! BUG! |
|||
| Death Level | In case you die in this level you will be send there. |
| Continue Level | In case you game over in this level you will be send there. |
| Music Track | Select Music |
| Event Direction | Set default event direction for this level 0 = Right, 1 = Left, 2 = Down, 3 = UP|
***

## Cam Lock Box (Event ID 41)
  
    Camera lock usually come in pairs. The "Direction" and "StValue" is switched to set the camera 
    in both directions according to the players movement.
    You set the address to compare against Ypos or Xpos
    Then set a proper compare Value. I use the event viewer to find a position in the main-panel.
    
    Look at the picture bellow and view existing camera locks and try to make sense of it.
    It might be hard to wrap your head around to set this compare table properly.
    (Almost feels like coding it in assembly hehe.. good luck)

    Every level has a compare table by itself so no worries you do not overwrite anything!

![campLock explained](https://github.com/bogaa/SC4Ed/assets/40161183/6ac0c57c-4c4d-47b5-9396-527de78c9794)

