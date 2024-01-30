**The editor itself is explained rather quick but this is a good time to learn about events (game-entity) and how they function.**


|Buttons| What it is used for|
|-------------------|--------------------------------------------------------------------------------------------------------|
|Left-Click|To select a event in main panel|
|"Prev Event" | To Travers events in order the game will see them backwards|
|"Next Event" | To Travers events in order the game will see them forwards|
|"Sort Event" | Order Events. (The direction to order is based on the level type.. wrong but works!)|
|Middle-Mouse-Button| Move selected event to current position|
|Right-Mouse-Button | Hold on the main window panel to move the view around. (Also use arrow keys or sliders)
|"Add Event" | A selected event can be cloned |
|"Delete Event" | A selected event can be deleted |


    Tip: Available events are shown at the top.  
    Then remember when the "Event" number is not in 
    order the game will get in trouble while 
    spawning. (Don't forget sorting!)

***

![Event Editor](https://github.com/bogaa/SC4Ed/assets/40161183/9a7cdc40-3ac8-4cb0-a002-cc73ece702c4)

***

## Event Info:


### Mask?
    If event "Type" 0 is selected! This will be a bit mask for sprite priority and 
    second quest appearing. (0x0c selects both)
    
    xxxx PQxx P=Priority 0x08
              Q=Quest 0x04

***

    If event "Type" 1 or 2 is selected! The mask is used as a index for spawn masking. 
    So there can not be 2 events on screen with the same mask.
    The editor will give you a unique number here when you add a event. 
    It is up to you to arrange them in some cases as needed. 

***

### Type
    
    Type 0: Is commonly used for enemies. The spawning is simplified based 
    on a trash-hold moving left/right for 0x80 pixels to start spawning in 
    that direction. The mask feature is used for secondQuest/spritPriority.
    

    Type 1:  The event is a candle! The mask feature is used the same way as 
    in "Type" 2 events. As it spawns the ID is moved to the SubID 
    of eventID 0x0e. (CandleMainID) (Then spawned in slot bottom-up)

    Type 2: As mentioned the mask feature is used to keep track of spawn state 
    and the editor will pick a unique number for you when adding a new event. 
    This events always appears in first or second quest and spawns are reliably. 
    For example Candles do not re-spawn and also not accidentally de-spawn. 

***

### Pos
    Event positions are used to decide when to start showing and give a initial value. 
    The handler first looks at event-number then position.

### EventID and SubID 

***

Here is a event [list](https://github.com/bogaa/SC4Ed/wiki/Event-List). 
I might update it when more questions arise about editing.   

***
    
    For any event type when the supID-range is a collectable-range it will drop the 
    collectable on a kill. (Collectable range in hex: 18-28, 58-68, 98-a8, d8-e8)
    
    The money bag (ID 0x22) is special
    since (0x62,0xA2,0xe2) are worth (300,500,700) instead of 200 points. 

***

### Unknown
    
    This is always set to 3 

***

### Spawn Handler Info
    There is a initial value set in what direction the events start spawning. 
    Odd number entrances flip this value around. So use the right entrance number! 
    
    The handler can not start the list from the middle! 
    And the events are loaded till they meet with the player. 
    
    Problems with wrong placed entrances are exits might trigger early, bosses start 
    or platforms draw collusion in wrong spots. Or events might fail to load till you move 
    in the other direction! So be mindful and try to understand what the game tries to do.
