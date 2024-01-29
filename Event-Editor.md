**The editor itself is explained rather quick but this is a good time to learn about events (game-entity) and how they function.**

* Left-Click to select a event.
* Use "Prev Event" or "Next Event" to Travers them in order the game sees them.
* Use "Sort Event" to order the events. (The direction to order is based on the level type.. what is wrong but works for most things)
* Middle-Mouse-Button to move selected event to current position.
* Hold Right-Mouse-Button on the main window panel to move the view around. (Also use arrow or sliders)
* A selected event can be cloned with "Add Event" or removed with "Delete Event". Available events are shown at the top. 
* Just remember when the "Event" number is not in order the game will get in trouble while spawning. (Don't forget sorting!)

![Event Editor](https://github.com/bogaa/SC4Ed/assets/40161183/9a7cdc40-3ac8-4cb0-a002-cc73ece702c4)


**Event Info:**

### Mask?
    If event "Type" 0 is selected! This will be a bit mask for sprite priority and second quest appearing. (0x0c selects both)
    xxxx PQxx P=Priority 0x08
              Q=Quest 0x04

    If event "Type" 2 is selected! the mask is used as a index to for spawn slot. So there can not be 2 events on screen with the same mask.

### Type
    
    Type 0 is commonly used for enemies. The spawning is simplified based on a trash-hold moving left/right to start spawning in that direction. 
    The mask feature is used different see above.
    
    Type 1 the mask feature is used the same way as in "Type" 2 events. **But it is a candle only.** As it spawns the ID 
    is wrapped into the SubID of eventID 0x0e. 
    For any event type when the supID range is a collectable it will be dropped on a kill. 
    The money bag (ID 0x22) is special
    since (0x62,0xA2,0xe2) are worth (300,500,700) instead of 200 points. 

    Type 2 as mentioned the mask feature is used to keep track if the event spawned and the editor will pick a unique number 
    for you when adding a new event. This event always appears in first or second quest and spawns reliably. It is keept
    track off in the current level. For example Candles to not re-spawn so does this type. 

### Pos
    Event positions are used to decide when to start sawing and give a initial value. The handler first looks at number then position.

### EventID

    event_ID_00          
    event_ID_01_Projectile  
    event_ID_02_Bone        
    event_ID_03_Ring        
    event_ID_04_PullBridge  
    event_ID_05_GoToOtherBG 
    event_ID_06_Platform    
    event_ID_07_MedusaHead  
    event_ID_08_Ghost       
    event_ID_09_porcupine   
    event_ID_0a_Dog         
    event_ID_0b_BonePillar  
    event_ID_0c_Bat         
    event_ID_0d_SecretMan   
    event_ID_0e_CandleMain  
    event_ID_0f_BookBird    
    event_ID_10_Bird        
    event_ID_11_SkellyWalk  
    event_ID_12_SkellyBone  
    event_ID_00             
    event_ID_14_PillarExit  
    event_ID_15_Exit        
    event_ID_16_Crusher     
    event_ID_17_MovingPlatform  sub0:l-r / sub1:5b u-d / sub2:8b u-d fast / sub3: 5b u-d / sub4: 7b u-d slow / sub5: triangle / sub6: Z
    event_ID_18 smallHeart
    event_ID_19 bigHeart
    event_ID_1a dagger
    event_ID_1b axe
    event_ID_1c holyWater
    event_ID_1d cross
    event_ID_1e clock
    event_ID_1f rossery
    event_ID_20 potion
    event_ID_21 heart
    event_ID_22 monyBag
    event_ID_23 doulbe
    event_ID_24 tripple
    event_ID_25 smallMeat
    event_ID_26 bigMeat
    event_ID_27 orb
    event_ID_28 oneUp
    event_ID_29_cashValueDispl 
    event_ID_2a_Bosses            
    event_ID_2b_ironGate          
    event_ID_2c_wallCorps         
    event_ID_2d_smalFlame        
    event_ID_2e_moon                  
    event_ID_2f_breakableBlock        
    event_ID_30_Frog                  
    event_ID_31_swordSkelly           
    event_ID_32_hangingSnakes         
    event_ID_33_coffineSnaper         
    event_ID_34_MudMan                
    event_ID_35_plant                 
    event_ID_36_SkellyHighFive        
    event_ID_37_CrubelingBlock        
    event_ID_38_AutoSpawner           
    event_ID_39_bridgeRobe            
    event_ID_3a_fallingWoodBridge     
    event_ID_3b_turningPlatform       
    event_ID_3c_leaveMan              
    event_ID_3d_bigFlame              
    event_ID_3e_gargoyle              
    event_ID_3f_waterDrip             
    event_ID_40_unusedTurningPlatform 
    event_ID_41_camaraLockEvent       
    event_ID_42_table                 
    event_ID_43_Spider                
    event_ID_44_fallingStalactite     
    event_ID_45_unused_fallingObj     
    event_ID_46_breakableStairs       
    event_ID_47_Unused                
    event_ID_48_hydraBossPlusMod7     
    event_ID_49_fanceVains            
    event_ID_4a_TurningPlatformSpikes 
    event_ID_4b_unusedBat             
    event_ID_4c_fishManSwiming        
    event_ID_4d_chandelireFalling     
    event_ID_4e_divingBat             
    event_ID_4f_donno                 
    event_ID_50_splashDonno           
    event_ID_51_fishmanJumping        
    event_ID_52_axeKnight             
    event_ID_53_axeProjectile         
    event_ID_54_zombieGhost           
    event_ID_55_invisablePlatform     
    event_ID_56_whipingSkelleton      
    event_ID_57_hunchBack             
    event_ID_58_harpie                
    event_ID_59_spearKnight           
    event_ID_5a_womanGhost            
    event_ID_5b_ghostMan              
    event_ID_5c_handsSwithSwordSkelly 
    event_ID_5d_5e_boneDragon         
    event_ID_5d_5e_boneDragon         
    event_ID_5f_ectoplasm             
    event_ID_60_fallingDagger         
    event_ID_61_SwingingSpikePlatform 
    event_ID_62_movingSpikes          
    event_ID_63_goldPlaSuckSplash     
    event_ID_64_SecretBlockCave       
    event_ID_65_fallingBlocks         
    event_ID_66_handFromGrave         
    event_ID_67_emptyEvent            
    event_ID_68_watchingSkulls        
    event_ID_69_redSkelly             
    event_ID_6a_fallingStone_beforPillar
    event_ID_6b_candleDog             
    event_ID_6c_cellingSkellyMod7     
    event_ID_6d_fuzzyBall             
    event_ID_6e_stealingHand          
    event_ID_71_horseHeadNormal       
    event_ID_70_graveDigger           
    event_ID_71_horseHeadNormal       
    event_ID_72_eye                   
    event_ID_73_clubGuy               
    event_ID_74_caterpillar           
    event_ID_75_shildGargoyle         
    event_ID_76_dancinCouple          
    event_ID_77_unused                
    event_ID_34_MudMan                
    event_ID_34_MudMan                
    event_ID_7a_carpetMonster         
    event_ID_7b_coffineCircle         
    event_ID_7c_gear                  
    event_ID_7d_stageB_bridge_gear_stair_platform
    event_ID_7e_headlessKnight        
    event_ID_7f_rockMan               
