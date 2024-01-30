## The properties menu has a bad bug. When you open it twice and save the ROM after. All the values will be set wrong and the ROM will crash.
## The workaround is to make backup ROMs what you should do anyway. If you like to set it back to initial values I made a [patch](https://www.dropbox.com/s/effwb2ehb5kg899/DoublePropertyFix.ips?dl=0) for it. 

***
    
    Player Box: Setting some property of the player.  (Selfexplaining)

## Exit (Event ID 15)

    In the Event Editor you find/select a subID of EventID15 then select the same 
    subID in the Properties menu.
    Select the "Type" of exit you like to use for the exit.
    Set "cmpValue" of the position where the exit should trigger.
    Choose "Exit Num" of the exit in the Transition box you like to use.

## Level Transition

    Make sure you got the "Exit Num" of the event in the Exit-Box to match. 
    Then select the Stage and Entrance you like to go to.

## Entrances


![ExitExplained](https://github.com/bogaa/SC4Ed/assets/40161183/8c21c712-efe0-4104-88d4-062ba94f08d1)

## Cam Lock Event ID 41
![campLock explained](https://github.com/bogaa/SC4Ed/assets/40161183/6ac0c57c-4c4d-47b5-9396-527de78c9794)

