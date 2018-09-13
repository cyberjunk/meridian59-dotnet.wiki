  * **Version 1.0.5.6** (2018/??/??)
    + Other: Water wading sound is now played when moving on water sectors
    + Other: Height differences are now immediately applied for teleports
    + Other: Collision detection has been rewritten (based on the new 105/112 server code)
    + Other: Optimized Sound/Music Handling (less RAM required)
    + Other: Optimized GC handling
    + Other: Set better default for mouse aim speed
    + Rendering: Fixed water shader showing incorrect water flow direction for water on walls
    + Rendering: Implemented 'Flashing' object animation (e.g. for detect invisible)
    + Rendering: Fixed ONCE animations (attacks/casts) not visible while moving (due being overlapped)
    + Rendering: Implemented rain weather effect and improved snow weather effect
    + Rendering: Improved mouseover and target effects
    + UI: Added 'Password Change' feature in Options window
    + UI: Game settings such as 'Grouping', 'Temporary Angel' and others are now correctly hidden until logged in/usable
    + UI: Fixed a bug preventing copy&paste in alias/groups editboxes in Options (only x64)
    + UI: Selected text is now correctly removed when text is pasted into editboxes
    + UI: Aliases can now be assigned to ActionButtons by drag & drop the alias icon 
    + ...

  * **Version 1.0.5.5** (2018/08/31)
    + Other: Fixed any latency above 1000ms shown incorrectly
    + Other: Added UDP pinging support for 105/112 to detect UDP transmission blocks for switch to TCP.

  * **Version 1.0.5.4** (2018/08/29)
    + UI: Dropping items from the inventory to containers like chests is now possible by simple dragging'n'droping the item onto opened chests contents list.
    + Other: Fixed a bug that could have caused slowed down movement speeds especially on low-end CPU systems.
    + Other: Support for new dynamic movement speed adjustements sent by the server (boost/slowdown effects).

  * **Version 1.0.5.1** (????/??/??)
    + Added more options for tweaking the camera: Collisions On/Off, Adjust Max-Zoom and Max-Pitch limits, Allow better control of camera aiming behavior (e.g. smoothness/delay) by distance and speed bars.
    + Fixed M59 timestamp rollover

  * **Version 1.0.4.9** (????/??/??)
    + Rendering: Object name labels increased quality, scaling and performance
    + Rendering: Moon and Sun are now always enabled regardless of 'New Sky' setting in options
    + Rendering: Directional light from sun or moon is now enabled regardless of 'New Sky' setting in options
    + Rendering: Legacy 2D objects (e.g. players) are now affected by sun/moon light
    + Rendering: Improved rendering performance of rooms with many active lights
    + Rendering: Remove most of the big performance penalty caused by moving sectors
    + Rendering: Fixed camera and name label adjustements for object size changes (e.g. morph and back)
    + Rendering: Frenzy sky is red at night (only at night)
    + Rendering: Added support for XLatOverride effect (e.g. used in Phase white-blending)
    + Rendering: Fixed issue with 2D objects being drawn unnecessarily many times at once (BP_CHANGE)    
    + Rendering: Fixed issue with avatar drawing incorrectly for a very short moment when entering a map.
    + Rendering: ParticleSystems must now define groups which they should be active (fix UW flames always on)
    + Camera: Added collisions with room as well as zoom and pitch limits (editable in configuration.xml)
    + Camera: Smoother aiming
    + Chat: History is not reset on quit anymore, only on shutdown
    + Chat: History increased from 100 to 200 messages
    + Chat: Can be flipped to 'plain' mode and back by right mouseclick (allows copy+paste)
    + Chat: Fixed issue with holding Shift or Ctrl down causing first key to be repeated several times
    + Chat: Translate existing chathistory on language change (limited if server is changed or players offline)
    + Chat: Fixed issue with paste action possibly triggered twice
    + Chat: Added german chatcommand triggers 'm' and 'mitteilen' for broadcast
    + Mininmap: Wall thickness increased
    + Mininmap: Player and objects have fixed size regardless of zoom
    + Mininmap: Offloaded to background thread (more FPS in game)
    + Mininmap: Size can only be adjusted in 32 pixel increments (HW requirement for performance)
    + Language: Correctly translate existing actionbutton spell/item names on language change (fix for gone on reload)
    + UI: Fixed issue with loadingbar being slower with VSync enabled
    + UI: Fixed new mail each open/refresh
    + UI: Pressing ESC on "drop amount window" caused the amount to disappear not the window
    + UI: Fixed ActionButton re-assignment not saved on quit
    + UI: Globe & Mail text stays (even on quit/toon change) until sent or client shutdown
    + UI: Fixed creating too large mails that get discarded/lost.
    + UI: Confirm/YesNo Popup can be dismissed using Return/ESC (No is default for YesNo)
    + UI: Get back from 'welcome' to 'login' also by ESC if focus is on background
    + UI: Show name of spell/action/item in tooltip of actionbuttons
    + Other: Fixed bug preventing rotation-keys to work while left-mouse button was down (first person?)
    + Other: Smoothened stepping up effect on objects (also avatar), fixes camera stuttering when walking stairs up
    + Other: Support for loading several Ogre related resources from ZIP instead of a folder
    + Other: Fixed crash on DM command after Admin UI has been opened and closed
    + Other: Speed-up room geometry creation time
    + Other: Upgraded Ogre from 1.10.0 to 1.10.5
    + Other: Upgraded CEGUI from 0.8.5 to 0.8.7
    + Other: Improved image cache handling, reduce micro lags due to large removals at once.
    + Other: Fixed issue with local avatar orientation not fully synced with server on aiming/yawing stop
    + Other: Improved support for switching monitors (still might need restart, but shouldn't crash or hang)
    + Other: Additionally 'prepare' OgreResource groups at loading-stage (even if not preloaded)
    + Other: More dev-data in Stats-Window
  
  * **Version 1.0.4.6** (????/??/??)
    + Discard network messages which are sent in between BP_REQ_QUIT and its BP_QUIT response. Fixes a rare bug preventing the user from correctly using "quit" and login again afterwards. Some players got stuck in the welcome screen without any further window showing.
    + Fixed icky-cave exit
    + Fixed magic item names not showing correctly in orange
    + Added "balance", "appeal" and "time" chat commands.
    
  * **Version 1.0.4.5** (2016/09/18)
    + Improved UI theme
    + Save and restore the previous open/close state of windows like Inventory, Chat, ..
    + Some new high resolution room textures
    + Added smart target selection for several actions like 'buy' or 'get'. These work without a target now (uses closest in front instead, like in classic client). Also trying to loot with an unlootable target will now popup the loot-list and trying to buy from a current target, which has no offers, will popup the offers from the closest NPC instead (if any).
    + Fixed an issue with sounds sometimes playing incorrectly at full volume for a short moment
    + Added new white minimap dot for players which have PvP fully disabled
    + Adjusted the default keybinding to better match the classic client (and ingame description on signs)

  * **Version 1.0.4.4** (2016/07/10)
    + Migrated to Visual Studio 2015
    + Migrated to .NET 4.6.1
    + Updated several third party libraries (libPNG, FreeImage, ...)
    + Reduced executable sizes by up to 40%
    + Reduced .mesh file-sizes, added LOD levels and upgraded their version
    + Enable HW mipmaps for non-power-of-two textures (reduces room loading times a lot)
    + Patcher now requires Admin rights (but will speed-up OgreClient startup by magnitudes)
    + Implemented proper object texture cache (fixed memory issues in very long sessions)
    + Fixed issue with some uppercase object names drawn incorrectly into two lines
    + Fixed issue with demo scene at login not correctly reloaded after logout
    + Several small performance tweaks
    + The minimap can now be resized (hold down your assigned modifier key while you mouse-wheel on it)
    + Holding down the mouse on the minimap-corners won't incorrectly drag the map anymore.
    + The minimap objects will be displayed like in classic client now (with inner/outter colors for some objects etc.)
    + Fixed a rare crash issue in 'Trade' window if the offered items amount was clicked
    + Fixed flickering spell, action and inventory object icon when dragged
    + Fixed issue with black object-names in UI introduced with OgreClient 1.0.4.3
    + New and consistent UI theme (by Morbus)
    + More responsive elements (blinking cursor for text-input, animation on hp/mp/vigor changes)
    + Several other UI improvements
  
  * **Version 1.0.4.3** (-)
    + See changelog on 105/112

  * **Version 1.0.4.2** (-)
    + See changelog on 105/112

  * **Version 1.0.4.1** (-)
    + See changelog on 105/112

  * **Version 1.0.4.0** (2015/10/17)
    + 103: Supports new preferences settings in 'Options' once player is logged in
    + 103: Compatibility fixes for Update 26 (1.0.16.0)
    + Both: Includes a new AdminUI for server admins (use old key-combo)

  * **Version 1.0.3.9** (2015/08/19)
    + 103: Compatible with internal changes in Update25
    + 103: Supports new serverstring instead of string for titles in look-at-player-info
    + Both: Supports v5 RSB files with additional lanuage code

  * **Version 1.0.3.8** (2015/07/24)
    + 103: Fixed some issues with inventory sorting
    + 103: Supports new Quests information
    + 103: Supports %r variables in chat
    + Both: Adjusted movement collision detection to better match old client behaviour.
    + Both: Don't 'pitch' 2D objects to face camera. Fixes issues with objects close to walls getting invisible.
    + Both: Fixed changed aliases not working correctly until restart.
    + Both: Added profiles for warrior, mage and hybrid to the avatar-creation-wizard.
    + Both: Fixed spellicons of recently bought spells not showing up in the action button grid slots until restart
    + Both: Fixed some issues with the chat message construction
    + Both: Slow down movements on water sectors correctly based on their 'depth' modifier flag

  * **Version 1.0.3.7** (2015/07/07)
    + Both: Fixed an issue with the UI not losing input focus correctly on mouse-down on non-ui area
    + Both: Added chatcommand 'quit', goes back to character selection screen
    + Both: Fixed an issue with the 'GuildInvite' action not assignable to an action button slot
    + Both: Enabled 'copy & paste' for alias keys and values in options
    + Both: Fixed an issue with the 'amount' field not editable for animated items in 'buy' or 'trade' window
    + Both: Added the 'About' box in the 'Options' giving credits to contributors, used engines, license owners etc.
    + Both: Added some directional sun light (from the Caelum sun) to the map elements
    + Both: Added max length for some UI inputs such as news globe posting inputs and others
    + Both: Implemented interactions with container objects such as chests (browse content by action 'activate', defaultkey: U, deposit by dropping inventory items on the chest)
    + Both: More new roomtextures contributed by players
    + Both: Updated .rsb files   

  * **Version 1.0.3.6** (2015/05/27)
    + 103: Compatible with Update 22
    + 103: Fix crash when dropping inventoryitem on empty inventory slot
    + 103: Supports floating point ROO format v14 (less 'cracks' in room geometry)
    + 103: Better support for different minimap dots (NPC/Survival Arena bosses/..)
    + Both: Minimap tweakings (Arrow for player/higher update rate/..)
    + Both: Added new chatcommand "deposit" to deposit money into the bank
    + Both: Removed the old launcher. Login screen and Options are now embedded in the gamewindow.
    + Both: Reassigning keybindings and switching most render options can be done at playtime.
    + Both: Fixed an error in the UI incorrectly upscaling some elements (such as the mouse cursor).
    + Both: Set the input cursor to the end of the text when 'scrolling' through the last sent chat messages.
    + Both: Fix incorrect texture align on some walls which have adjacent sloped sectors.
    + Both: Weapon/shield overlay in first person camera mode are now upscaled with window resolution
    + Both: Simple 'water' effect for floor water-textures
    + Both: Attacking without target (closest enemy) now possible
    + Both: Spell list improved. Pressing key jumps to first item, arrow up/down work.
    + Both: Fixed a bug with the Splash Notification area preventing other windows from being moved correctly
    + Both: Fix sound playback issues - fade with distance, correct positioning on 3D soundsystem playback.
    + Both: Fix avatar attached light initially not visible in 1. person mode after login or roomchange (glow-weapon, torch)
    + Both: Remembers and auto reselects the last played character/accountslot.
    + Both: More new room textures
    + Both: Supports alias commands (used for banners etc.)
    + Both: Improved preloading speed of legacy resources if enabled (multithreaded)
    + Both: UI layout changes are saved for next session
    + Both: Switched shaders from CG to HLSL
    + Both: Requires .NET 4.5.1 and is NOT compatible with Windows XP anymore
    + Both: Lots of other small changes

  * **Version 1.0.3.5** (2015/04/21)
    + 103: Updated resources to Update 21 (1.0.11.0)
    + 103: Major rooms cleanup. Rooms perform better and might look better in 3. person.
    + 103: Basic support for temp safety and grouping toggle (by chatcommands "tempsafe" and "grouping")
    + 103: Allow persistently sorting inventory items by drag & drop
    + 103: Added connectionprofile for german server 112 (103 variant of the game)
    + 101: Added connectionprofile for german server 115 (101 variant of the game)
    + Both: Supports IPv6 connections (Note: No server supports this so far, work in progress)
    + Both: Improved room renderspeed (more FPS!)
    + Both: Improved decoration (grass) creation speed (also supports sloped floors now)
    + Both: More new roomtextures
    + Both: Fix some walls marked as not to show up on minimap still showing up
    + Both: Improved sector movements
    + Both: Increased the maximum simultaneously rendered point lights from 36 to 48
    + Both: Fixed some ceilings not shown in case floor had no texture
    + Both: Added option to invert mouse y axis on mouse-aim
    + Both: Added LoadingBar progress for preloading legacy resources and roomtextures (no more freeze)
    + Both: Make actionbuttons assignments with inventory items persistent across serversaves/restarts in case the name of the item is not unique enough (e.g. disciple robes)
    + Both: Fix vsync, disable-3d-models and disable-new-roomtextures options not correctly saved

  * **Version 1.0.3.4** (2015/02/15)
    + Improvements to the renderer: more FPS on heavy scenes, more correct texture changes
    + Improved room loading speed
    + More new roomtextures provided by player Nathak
    + Replaced incorrectly shipped VS2012 runtime dlls with VS2013
    + Prevent adding the same item to a trade several times
    + Correctly clear out own offerlist after rejected/or silently accepted trade-offer
    + Correctly hightlight mousover/target on half-transparent objects (like ghosts/spectral mummy)

  * **Version 1.0.3.3** (2015/01/21)
    + Switched particles engine from ParticleFX to ParticleUniverse
    + Added snow weather effect
    + Upgraded to Visual Studio 2013
    + Added new palette transformations (103)
    + Compatible with Update 18 on 103
    + First version requiring DIFFERENT builds for 101/103

  * **Version 1.0.3.2** (2014/12/20)
    + Fixed a bug with the new roomobject viewer not hightlightning all faction soldiers correctly.
    + Fixed a bug with a super-short movement animation replayed in case objects moved to their current location (=not moved).
    + Removed empty "Invite" tab from guild window
    + Tweaked mouse-behaviour on window switch/leave/enter
    + Partial support for snow textures
    + Updated resources to Update17 on 103

  * **Version 1.0.3.1** (2014/12/03)
    + Improved render performance
    + Added chatcommand history (keyboard arrows up/down scroll last sent messages)
    + Adjusted projectile movement speeds to old client values, also fixed a bug with projectiles not reaching the player when moving.
    + Added new chatcommands "rest" and "stand"
    + Added new action "GuildInvite"
    + Fixed a bug with players sometimes not shown correctly in target window
    + Added a new UI window "RoomObjects" (open by double-click minimap)
    + Fixed a bug with the Riija temple bridge
    + More new roomtextures (provided by player Nathak)
    + Updated resources to Update16 on 103

  * **Version 1.0.3.0** (2014/11/20)
    + Fixed a bug showing name of invisible players in trade-window
    + Added new config option "disable mipmaps". Use this ONLY if you have some texture issues with older GPUs (does not solve all and may decrease FPS)
    + Improved performance of legacy 2D object composing by GDI+.
    + Added new config-option to compose 2D legacy objects by DirectDraw (looks a bit worse, but will be a lot faster!)
    + Chat will only update at a maximum of 2 times per second. Improves chat-peformance on heavy load (e.g. extreme PvP/events)
    + Adjusted object movement approximation/smoothening to old client behaviour (and new Update15 changes on 103).
    + Updated resources to Update15 on 103
    + Includes lots of awesome new room textures (provided by player Nathak)
    + Degraded caelum shaders (new sky/sun/moon) from ps_3_0 profile to ps_2_x (very old/low gpu may still crash at loadingbar->disable new sky in options)

  * **Version 1.0.2.9** (2014/10/31)
    + Fixed a bug with the RETURN key not setting focus to chat input sometimes
    + Fixed startup crash of x64 build on Win7
    + Added game window icon
    + Improved parsers for chatcommands (tell/cast/..), now giving more chat feedback about possible errors (no player with that name/...)
    + Added limit for chat-history (fixes a reason for small lags after long play)
    + Chat does not autoscroll anymore if not scrolled to bottom.
    + Implemented ignore feature (checkbox in who-list)
    + Changed the background of UI elements (except chat) to slightly transparent black
    + Fixed a bug with some UI lists (e.g. spells) sometimes not showing the last entry.
    + Updated resources to update 14 on 103
    + Added auto-move toggle key (numlock by default)
    + Other minor improvements

  * **Version 1.0.2.8** (2014/10/23)
    + Fixed lots of small memory leaks
    + Improved optional preloading (see options, now done at loadingbar)
    + Added config option to disable "loop" sounds (these are most likely atmospheric)
    + Fixed some mouse-cursor issues on focus change/leaving the window
    + The game-window can now be moved to another display without a crash (will still create a small freeze and a memory usage peak)
    + You can log back in after a disconnect (or any bounce back to the launcher) without restarting the game process.
    + Increased the amount of ActionButtons from 24 to 48 (4 rows)
    + Replaced the ugly minimap texture with a nicer one (thx to Morbus)
    + Fixed incorrect stretching for non 4:3 window resolutions
    + Fixed a small issue with movements related to resting
    + Slightly adjusted some default positions and sizes of UI elements, as well as some transparencies.
    + Pressing RETURN at the chatprompt now gives input focus back to the game (was waiting for next input before)

  * **Version 1.0.2.7** (2014/10/11)
    + Fixed admins/superdms and other playertypes hanging on ceiling
    + Supports some special gray colored objects like statues, stonetrolls and..
    + Supports all color modifications for weapons/armor/shields etc.
    + Updated irrKlang sound-engine to 1.5.0
    + Client is now available in 64-bit also (subfolder x64, works in win 8/8.1 only)
    + Adjust movement speeds
    + Fixed a bug with integrated the M59 clock (+-1 hr)
    + Slightly adjusted some new textcolors to new values
    + Contains a first preview of a new sky/sun/weather module (Caelum)

  * **Version 1.0.2.6** (2014/09/30)
    + Fixed some issues with invisibility and the target window (hide name, hide image without DI, react correctly for detect invis etc.)
    + Fixed non working tooltips
    + Set minimum distance player has to stay away from wall more correctly to legacy client value.
    + Fix a camera bug locking the camera when pitched to limit
    + Possibly fix some issues with short 1. time freezes on compositor effects (pain, blind, blue/green flash)
    + Fixed some object color issues.
    + Added new moderator color on 103
    + Implemented the guild-shield tab / configurator
    + Allow cut/copy/paste for selectable text/boxes (not chat)
    + Fixed missing MOTD message

  * **Version 1.0.2.5** (2014/09/13)
    + Added support for the new chatcolors on 103 and Daenks new playercolor
    + Fixed non working invis effect on objects
    + Do not show invisible objects on minimap
    + Add support for FlashXLat effect (blue/green screenflash for some spells)
    + Fixed a bug which prevented running multiple instances of the game from same directory.
    + Fixed an issue with options window freezing when using the slider controls (e.g. decoration intensity or music volume)
    + New camera smoothening to reduce stuttering on mouse aiming
    + New config option to adjust mouse-aim-speed and keyrotate speed

  * **Version 1.0.2.4** (2014/08/18)
    + Fixed some bugs with the 1. person player overlays
    + Supports orange objectnames for magic items
    + Fixed some chat issues with %d variables
    + Ingame mail is now available
    + Implemented new guild creation at Frular
    + Fixed a bug which prevented you from opening the buy window again when it was closed by ESC.
    + Added support for ObjectContents like content of guildhall chests or reagent bag.

  * **Version 1.0.2.3** (2014/08/01)
    + Fixed key repeat rate in some UI inputs (chat..)
    + Allow grass decoration definitions in external file (grass.xml)
    + Fix key assignment code for action 14
    + Fix some issues when rebinding keys
    + New Chat.log file storing current/last chatlog
    + Fix movement issues on very fast systems. The tickrate (=FPS) is now limited to 1000. Also generally improves FPS at the cost of cpu load.
    + Added movement collisions with other objects which have NOMOVEON flags set (works a bit different than the original client, you can't get fully blocked - instead you kinda "slide along" it, like with walls).
    + Fixed some missing wall collision when passable flag is dynamically modified by BP_WALL_ANIMATE message
    + Added options in the launcher to disable new roomtextures and 3d models (legacy mode)
    + Fixed an internal core-library bug causing crashes in rare situations.
    + Added playeroverlays (weapon/shield/...) when camera is zoomed into 1. person (first version, barely tested :) )
    + Resynced resource package with latest Update 11 on server 103

  * **Version 1.0.2.2** (2014/07/13)
    + Fixed a bug which could crash the client on roomchange
    + You can now create a new avatar with this client and you can suicide an existing one. Still requires some beautification, but does basically work.
    + There are a few, new high-quality textures for tos adventurer hall shipping with this version. To demonstrate the capability of loading new roomtextures, additionally some of the grass floortextures have been replaced.
    + First version of a "decoration or map-improvement engine" which enables client-only small room decorations on floors. For now this is limited to grass on a few grass floor-textures (set intensity in options), but I will enhance this in future versions (Rocks & Dirt on roads, real tree replacements for wood-walls, real water for water-floors, ...)

  * **Version 1.0.2.1** (2014/04/29)
    + Fixed a bug which prevented inserting numeric values in some textboxes
    + Added newsgroup/globe respond/new message
    + Added emote chatmessage
    + Fixed some object coloring (still incomplete for uncommon colors)
    + Lots of refactoring in core components.
    + First version of a simple avatar creation wizard (preview, not yet fully working)
    + Added "withdraw" chatcommand to withdraw money from bank

  * **Version 1.0.2.0** (2014/02/22)
    + Fixed a bug which prevented opening the object and player details window again, if it was closed by ESC key.
    + Fixed saving/loading of assigned ActionButtons from config
    + Added Exile button to Guild window
    + Fixed a bug that kept the trade-window open when offering to NPCs which are not responding with items (e.g. offer money to banker).
    + Updated Ogre3D from 1.9.0 RC to 1.9.0 final
    + Updated CEGUI from 0.8.2 to 0.8.3
    + Link everything statically (if possible), less DLLs, bigger EXE.
    + Fixed some compatibility issues/crash on older graphic cards (there are still others)
    + Better compiler optimizations and other improvements (more FPS!)
    + Adjusted for Update8 on 103
    + Ships with the DLLs from the proprietary dependencies (DX9/VS2012 runtime). This possibly makes installing them obsolete from now on (not yet fully tested).

  * **Version 1.0.1.9** (2014/02/16)
    + Fixed a bug that crashed the client (related to avatar/room buffs)
    + Some parts of the guild window are now available (not complete)
    + Focus chatinput when pressing return without another window focused. Unfocus chatinput by pressing escape.
    + Drastically speed up compilation time by using precompiled header
    + Allow selecting display in options (for dual/triple head systems). DO NOT MOVE THE GAMEWINDOW ACROSS SCREENS. This still crashes at least at next roomchange.
    + Allow disabling window-border in window-mode. Disable it and set resolution to your currently active display resolution to get so called "fullscreen without input lock".

  * **Version 1.0.1.8** (2014/02/07)
    + Completely replaced Miyagi UI framework with CEGUI framework.
    + Fixed some issues on very fast systems
    + Allow globes reading (no writing yet)
    + Allow targetting inventory objects (for enchanting, conveyance)
    + Chat supporting Meridian 59 chatstyles
    + Lots of other overlay UI related changes.

  * **Version 1.0.1.7** (2014/01/06)
    + Adjusted for Update5 on 103. Also should now survive updates completely (still depends on what was changed, the 3D client is not auto-updated, just server-related things).

  * **Version 1.0.1.6** (2013/12/13)
    + Improved camera aiming (hide and restore cursor at old position)
    + Fixed a camera bug when switching windows tabs/minimizing the game window
    + Keeping an ActionButton hotkey pressed now repeats execution of the assigned element(s).
    + Allow assigning multiple bindings for one key
    + Allow assigning one of the actions to rightmouse-click on highlighted/mouseover room object (adjustable in config, won't change your current target)
    + Loot action without having a target now automatically loots everything in range (was with modifier before)
    + New default keybinding/config
    + Improved NextTarget function (cares more about distance)
    + Show assigned keys on ActionButtons (kinda ugly...)

  * **Version 1.0.1.5** (2013/12/11)
    + Refactored UI input injection (should fix a reported startup crash on some systems)
    + Adjustable movement & orientation update rates in launcher/config
    + Should now support updates of M59 legacy resources initiated by server.
    + Compatible with update 3 on 103

  * **Version 1.0.1.4** (2013/11/30)
    + Fix walltextures on sectormove
    + Fix sectormove bug (appeared when affected by new move but was not finished with last one)
    + Supports height offsets for 2D objects like feys (and levers, ...). There might still be a bug with this.
    + Supports sector depth adjustements (e.g. sink objects in water)
    + Fixed falling behaviour (accelerated now instead of linear) 
    + Loot everything in range if loot action is triggered with modifier key
    + Fixed a bug that crashed the client when double clicking inventory items too fast (and consuming the last one from the stack)
    + Fixed visibility issues on some sectors/walls when moved (e.g. raza dungeon chamber)
    + Compatible with update 2 on 103

  * **Version 1.0.1.3** (2013/11/25)
    + New key for closing focused window or untarget current target (default ESC)
    + Fixed ActionButton02 key assigning
    + Whiteout effect (dazzle)
    + Blur effect (drunk)
    + Honor server-set avatar-orientation (blind orientation mess-up and other server created orientation adjustments)
    + Don't try to yaw when paralyzed.
    + Supports DM chatcommands (if admin): dm, go, goplayer, getplayer
    + Fixed a bug that asked for an amount when tried to drop non-stackable item
    + Fix some trading UI issues and let user inspect offered items.
    + Fixed a bug which may not have shown all spells in the spelllist in case it was too many.

  * **Version 1.0.1.2** (2013/11/20)
    + Now works with systems not having a soundcard (crashed before)
    + User created roomtextures don't need to be added to dummy.material anymore
    + Added rsc0000-103.rsb (fixes issues with update1 on server 103)
    + Allow user to specify the amount to drop for stackable items
    + Support hanging objects (kriipa)
    + Fixed a bug which may have teleported you up a wall when sliding along    
    + Added chatcommand for cast, also works with shortened spellnames
    + Highlight roomobject on mouseover
    + Trading with NPC and players

  * **Version 1.0.1.1** (2013/11/17)
    + Highlight currently selected target in engine
    + Changed shadowform black to use shader
    + Added possible transparency for objects (25%, 50%, 75%)
    + Added shaderbased invisiblity effect
    + Add splash notification for "Saving", block input and others when occuring.
    + Don't draw minimap when blind
    + Allow usergenererated 32-Bit roomtextures by adding correctly named PNG in folder 'roomtextures'
    + Slightly redesign targetpanel (center name, add shortcuts for actions)
    + Fix a camera bug
    + Colorize FPS/RTT

  * **Version 1.0.1.0** (2013/11/14)
    + Don't try to run if vigor < 10
    + Fix a camera bug that could start rolling the world upside down.
    + Corrected sector move-speeds
    + Added a different rsc0000-git.rsb for GIT-build-server connections
    + Added connection entry for 103 (and localhost for testing)
    + Increased splash notification size and added "Paralyze" for Hold
    + Allow yawing by keypress while resting (mouse already worked)
    + Fix falling out of rooms (happened at some exits)
    + Block movements between roomloading and roomobjectsloading (fixes a rare teleportation bug when changing rooms)
    + Fix login error for MD5 password hashes containing 0x00 bytes.

  * **Version 1.0.0.9** (2013/11/10)
    + Fix some wallside-texture-changes
    + Handle left-mouse-click conflict between targeting/aiming by delay
    + Fix a bug that blocks you by low ceilings which should not.
    + First compositor based effects (black, invert, pain, ..)
    + Jala songs music change
    + Replaced loading bar (was using different UI technique)
    + Objects on moving sectors now move with them
    + Fixed a bug that crashed the client when pressing TAB in some UI windows
    + Very simple "SplashNotifier" text (only for "Resting" right now).
    + Simple nightvision effect (lights need lots of tweaking in general)

  * **Version 1.0.0.8** (2013/11/04)
    + Add movement collisions caused by ceilings
    + Music playback
    + Fixed some issues with shader (2D objects / map)
    + Fix incorrect "jumping" of 2D objects when image changes
    + Increase name text quality and decrease size
    + Remove avatar when zooming into 1. person camera mode
    + Don't make own avatar selectable by click (use other variants)
    + Fix some issue with player names that could crash the client.
    + Performance improvements for rendering dynamic map parts (more FPS!)
    + Many small ones

  * **Version 1.0.0.7** (2013/10/22)
    + New config-setting to allow specifying the maximum size of 2D object textures.
    + Iterate overlapping targets distance-ordered by keeping SelfCastModifier (ALT) pressed (left-clicking).
    + Prevent camera from pitch-over
    + Prevent camera from zoom-over
    + Allow up to 3GB RAM usage
    + Basic sector-movements (kraanan temple, brax elevator, ...).
    + Many small ones

  * **Version 1.0.0.6** (2013/09/12)
    + No new features, but a complete remake of the used engine. The game no longer uses Mogre 1.7.3, but instead directly uses Ogre 1.9.0 . This required me to port two components from C# to C++ CLI, but now the game has a much safer future regarding it's engine.

  * **Version 1.0.0.5** (2013/08/25)
    + Fixed/improved support for server-side walltexture changes
    + Improved visibility check
    + Safety on/off switch in bar at top
    + New "Activate" action for levers, mananodes, ...
    + Optimizations / slightly reduced CPU load
    + Remove/re-add names for invisible players
    + Avatar's image now can change to creatures in case of morph
    + Missing WAVs don't crash the client anymore (logged in Debug window)
    + Improved ObjectInfo window, now basically supports additional text (like for books)
    + Meridian 59 clock in bar at the top
    + Basic support for projectiles! (fireballs, arrows, test your bonkstick!)
    + Many small fixes/improvements

  * **Version 1.0.0.4** (2013/08/17)
    + Scrolling textures. The underworld and the water moves now!
    + Client side visibility checks! Please report any mismatch with official client (when an attack is possible in one but not in the other client)
    + NextTarget feature allowing you to switch between targets around you. Has big range for targets in front of you and small range for targets behind you. Also prefers to target guild enemies first!

  * **Version 1.0.0.3** (2013/08/10)
    + No DebugForm in release builds anymore (-> use debug build).
    + Updated Miyagi component to new version.
    + New target panel showing your current target name and picture.
    + Slightly improved targetting (still issues)
    + Detect unset character slots and deny using them at character selection (crashed before). Still no creation wizard.
    + Improved and cleaned up chat feature. Embedded style markup is extracted to info structures, but not yet used (3 fixed colors only right now). Chat input improved.
    + Trigger room collision earlier at a min. distance not at intersection itself (like official client).
    + Support invalidation/re-requesting of info after server save cycle (keeps working after saves now).
    + Many small ones...

  * **Version 1.0.0.2** (2013/07/29)
    + Redesign of info bar on top of screen
    + New icons for Actions
    + More actions (not all working)
    + Persistent ActionButtons from configuration.xml (inventory item issues)
    + Default ActionButtons for first toon login
    + Allow keybinding for all 24 ActionButtons in Launcher
    + Self-Target key modifier (default: ALT). Target yourself without untargetting your target.