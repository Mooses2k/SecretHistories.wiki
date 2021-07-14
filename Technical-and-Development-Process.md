### 7. TECHNICAL

### 7.1. TARGET HARDWARE

* Low-end gaming computer
* HTML5 if possible


### 7.2. DEVELOPMENT HARDWARE AND SOFTWARE

Godot, GDScript, JSON

https://github.com/nezvers/Godot-GameTemplate
    and other templates for boring stuff

eventually referencing code from ic3bug’s Multiplayer FPS template


### 7.3. NETWORK REQUIREMENTS

tk


### 7.4. DEVELOPMENT PROCESS

CREDITS

Design
* Mooses2k

Programming
* crazyStewie
* Mooses2k

Art
* pratamacam
* jlmodels
* itch.io etc artists (add as use)

Writing
* Mooses2k

Testing


DEVELOPMENT PROCESS

use Github Projects board, break into two-week milestones

"We don't use a monolithic GDD that evolves during development, but rather a document that can be used by the team to get up to speed. Then, a few corrections are made to reflect the feedback or ideas of the team during the Game Design phase.
"Once production has started, we no longer update the GDD, all new ideas go straight into the board, some of them prioritized (Priority 1 to 3, being 1 a Must do, 2 a Will do, and 3 a nice to have) and some of them into an "Ideas" column to be evaluated at a later time."

have a constraint list (scope, what is this game not)
* no text?
* minimal UI in game?
* no bars, numbers for stats; descriptive words
* Should be possible to no-damage run, speedrun, etc with extreme skill

Tag Github issues good for first timer


MOVE TO ISSUES AND SET APPROPRIATE MILESTONES

NEXT TASKS FOR PROTOTYPE

Mooses2k:

* make design doc (use wireframes for screen and game flow; pictures, mood boards for art style; Github + kanban - don't spoil story (allow many people to work with the millenialist cult idea, but don't spoil core story); move missing mechanics etc from wiki to this list below or straight to Issues in Github
* check Pixel Dungeon for good random gen ideas (rec by crazyStewie)
* note art specifications (walls and floor dimensions, origin, alignment) - make walls slighter bigger for better corners and SOP it? 0.1 inside cell, 2m wide, 3m tall not overlap into next cell; have separate common corner piece
* also, slow the ghost down to half that speed, also zombie should have same speed (half current ghost)
* mess with particle effects tutorial for smoke and hit effects
* simple moody ambient noise/music loop

crazyStewie:
* meaty shotgun - https://victorkarp.wordpress.com/2019/09/24/godot-engine-creating-a-shotgun-using-multiple-raycasts-at-the-same-time/
* good configurable gunsmoke, light, & sound - and add it for shotgun
* cultist and zombie enemies - good hit effects, knockback, basic AI states: idle, random patrol, chase, grab (for zombie - should slow down player), attack (shoot for cultist, has shotgun)
* make lantern flicker a bit and be a little wavy

---INITIAL PROTOTYPE DONE---

* better player model w/ sword, shotgun
* player animations - idle, walk, sprint, shoot, melee 1 2 7 cuts
* better zombie model w/ aimations - idle, walk, grab, bite from grab, ragdoll die

---BASIC ANIMATIONS PROTOTYPE DONE---

* luck for player
* melee - different hitboxes for foible and forte of weapons, different hurt boxes for graze, solid hit, & critical
* grabs and holding thrust in enemy and moving them, throwing to ground
* stomp on ground
* doors gridmap & make them functional
* kick doors open
* throwable consumables like dynamite & firebombs
* wounds, ailments, assorted nastiness
* non-blatant UI for things like luck (2 luck rings around player that show when HUD shows (changing weps), 3rd hit kills), stamina (heavy breathing), wounds (bleeding, limp, dialogue about being unable to move arm, etc)

---COMBAT PROTOTYPE DONE---

* candles, candleabras, torch scones, braziers (kickable to spill), and gas lamps in environment - some lit at start, lightable with use key
* inventory & character sheet
* luck restore items
* armor
* weapons & ammo system; add some weapons
* weapon switching
* basic reloading based on ammo in inv
* offhand items/consumables & switching
* items drop near to where dragdropped or cursor pointing if keypress
* furniture, chests, bookcases, deco, and loot added to level gen
* can stake doors closed
* traps
* test options for mousewheel

---INVENTORY & WORLD OBJECTS & LOOT PROTOTYPE DONE---

* better world art - final decision on art assets (voxel/low-poly?)
* surface graveyard/church level with its own tileset
* simple weather/fog/dust effects system
* more random stuff on ground, tables, chairs, bookcases; better room building based on purpose of room; perhaps basic vaults/tombs
* basic UI main menu - start or quit, in game: ESC pauses game, brings up main menu
* death effect, message, & return to main menu
* ambient sound, music (on the graveyard on the surface and in vignette and main menu), sound effects

---ART & UI PROTOTYPE DONE---

* detection of how much light is on player (just if in Light's area?)
* stealth - noise & enemy senses (cones for vision, should see player-held light, sound reduced by walls/doors)
* more enemies & AI
* level atmosphere such as fog, ambient noise, vermin/crows, level feeling messages

---STEALTH PROTOTYPE DONE---

* JSON support for vaults/tombs, enemies, items for easy entry for contributors and scaling
* multi-tile prefabs, vaults, & levers
* tombs & dark areas
* maybe graveyard surface level before entering the depths
* build single story w/ level progression and finale (themed areas) - first campaign ala Infra Arcana

---LEVEL GEN MILESTONE DONE---

* more items and weapons & item identification (common and pedantic gun names too)
* more enemies that use special mechanics, AI
* enemy factions that interact
* tutorial adaptive help or tutorial mission & help system (just documentation maybe as part of a basic journal system)
* maybe tut section then Hotline Miami/Katana Zero style vignette before main mission
* special mission mechanics - in this case, probably just sanity
* experience from discovery and loot and missions completion (OSR-style); feat selection system
* fiddly gun reload system ala Receiver
* breakable and burnable objects/furniture
* save/load
* "market" - RPS, GitHub, Roguebasin, itch.io, etc

---SINGLEPLAYER ALPHA DONE---

* multiplayer coop
* ramps/stairs & aiming up and down, jumping, mantling, crouching for sound and cover
* FPS mode
* consider 'carryover' after death roguelite options and implement if desired (mainly just story now, story isn't always effed if you die many missions)
* more foes & obstacles & challenges
* multiple storylines & more player characters
* expedition system, conversation system, buying gear, etc
* journal system to track notes, objectives, expedition stuff, characters, factions (optionally even make it a case file where player can piece together parts of story to figure out what's really going on)
* easy difficulty mode (allow option to restart mission or accept death and move on)

---ALPHA DONE---

* better procgen levels (different styles: caves, train, mansion, graveyard, etc)
* more tilesets
* broad testing, optimizations, & bugfixes like: make Stewie's visibility camera follow player for visibility optimization
    ...

---BETA DONE ("RELEASE")---

* traitor mechanic - needs design
* message history and graveyard files ala roguelikes
* Noita fluid physics - fire, oil, water, sand, etc
* Fashion Souls & more and more objects, characters, etc
* crowd-sourced stories/levels (and programming & other assets etc, as it's FOSS)
* totally unnecessary crafting system cuz every game needs one apparently
* CDDA JSON compatability
* completely integrate CDDA to make it basically realtime CDDA
* GPT-3 NPCs :)
* a pony

---PONY MILESTONE---
