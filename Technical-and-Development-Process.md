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


MOVE TO ISSUES AND SET APPROPRIATE MILESTONES - CHECK WITH STEWIE
NEXT TASKS FOR PROTOTYPE
* make design doc (use wireframes, pictures, bullet lists, mood boards for art style; Github + kanban - don't spoil story (allow many people to work with the millenialist cult idea, but don't spoil core story); move missing mechanics etc from wiki to this list below or straight to Issues in Github
* check Pixel Dungeon for good random gen ideas (rec by crazyStewie)
* discuss art specifications (walls and floor dimensions, origin, alignment) - make walls slighter bigger for better corners and SOP it? 0.1 inside cell, 2m wide, 3m tall not overlap into next cell; have separate common corner piece
* topdown 3D aiming and functional hitscan ‘pistol’ (currently needs to be inside enemy)
* meaty shotgun - https://victorkarp.wordpress.com/2019/09/24/godot-engine-creating-a-shotgun-using-multiple-raycasts-at-the-same-time/ ; light flash, smoke
* ghost enemy ala Mazin’Dark (because it’s almost done) - AI should allow moving through walls but slower than player and only track player when close, should also be invisible, undamagable, and only detectable by sound and by being hit
* cultist and zombie enemies - basic AI, good hit effects, knockback
* make lantern flicker a bit and be a little wavy
* simple moody ambient noise/music loop

---INITIAL PROTOTYPE DONE---

* better player model w/ sword, shotgun
* player animations - idle, walk, sprint, shoot, melee 1 2 7 cuts
* better zombie model w/ aimations - idle, walk, grab, bite from grab, ragdoll die
* good configurable gunsmoke, light, & sound

---BASIC ANIMATIONS PROTOTYPE DONE---

* melee - different hitboxes for foible and forte of weapons, different hurt boxes for graze, solid hit, & critical
* grabs and holding thrust in enemy and moving them, throwing to ground
* stomp on ground
* doors gridmap & make them functional
* kick doors open
* wounds, ailments, assorted nastiness

---COMBAT PROTOTYPE DONE---

* candles, candleabras, torch scones, braziers, and gas lamps in environment - some lit at start, lightable with use key
* inventory & character sheet
* weapon switching
* offhand items/consumables & switching
* basic reloading based on ammo in inv
* items drop near to where dragdropped or cursor pointing if keypress
* furniture, chests, bookcases, deco, and loot added to level gen

---INVENTORY & WORLD OBJECTS & LOOT PROTOTYPE DONE---

* better world art - final decision on art assets (voxel/low-poly?)
* more random stuff on ground, tables, chairs, bookcases; better room building based on purpose of room; perhaps basic vaults/tombs
* basic UI main menu - start or quit, in game: ESC pauses game, brings up main menu
* death effect, message, & return to main menu

---ART & UI PROTOTYPE DONE---

* detection of how much light is on player (just if in Light's area?)
* stealth - noise & enemy senses (cones for vision, should see player-held light, sound reduced by walls/doors)
* more enemies & AI
* level atmosphere such as fog, ambient noise, vermin/crows, level feel messages

---STEALTH PROTOTYPE DONE---

* JSON support for vaults/tombs, enemies, items for easy entry for contributors and scaling
* multi-tile prefabs, vaults, & levers
* tombs & dark areas
* build single story w/ level progression and finale (themed areas) - first campaign ala Infra Arcana
* more items and weapons & item identificaion (common and pedantic gun names too)
* more enemies that use special mechanics, AI
* advanced reload system
* save/load

---SINGLEPLAYER ALPHA DONE---

* multiplayer coop
    ...everything else not slated for "DLC"
* ramps/stairs & aiming up and down, jumping, mantling
* FPS mode
* breakable and burnable objects/furniture

---ALPHA DONE---

* better procgen levels (different styles: caves, train, mansion, graveyard, etc)
* more tilesets
* more foes & obstacles & challenges
* multiple storylines & more player characters
* expedition system, conversation system, buying gear, etc
    ...

---BETA DONE---

* broad testing, optimizations, & bugfixes like: make Stewie's visibility camera follow player for visibility optimization

---"RELEASE"---

* fire, oil, water, sand, etc
* Fashion Souls & more and more objects, characters, etc
* CDDA JSON compatability
* crowd-sourced stories/levels (and programming & other assets etc, as it's FOSS)
* GPT-3 integration :)
* a pony

---PONY MILESTONE---
