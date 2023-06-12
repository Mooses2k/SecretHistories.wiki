### 5. INTERFACE

### 5.1. VISUAL SYSTEM


HUD diagetic
* how you're moving, bloody, dripping blood, shivering, heavy breathing, etc

minimum of UI (avoid bars, numbers, etc)
* two small rings around base of player for luck (only shown upon inventory interaction or main menu press, or when losing one
* heavy breathing for stamina?
* bleeding and favoring limbs/wobbling for injury; shrinking, red vision
* remembering/physically checking ammo remaining
* if do have popouts, keep to sides of screen, not a toolbar on bottom, right-side, left-side slideouts for inv and char? keep center play space more square?

Mundaun auto zoom in on paintings in center of screen and nearby while stationary, with a subtle sound effect

have message history like a roguelike?
Graveyard file shows it too

Default FOV on PC will be a claustrophobic 75*


### 5.2. CONTROL SYSTEM

The general idea is for the keys and buttons used to be as close to where they'd actually be if this was a real gun used in that hand - has the fiddliness of Receiver's guns that make them feel 'real' rather than the Left-Click to shoot, Left-Click when empty to reload sort of deal. Makes the experience weightier, slower, tenser. Yes, it means different types of guns have different ways of working them...like real life. Teach the player slowly, starting with something relatively easy like a lever-action rifle. Guns didn't fire fast in this era unless you were an expert gunslinger - this should be simulated with feats that improve various skills & speeds

Better to have fewer keys, overloaded uses rather than TOO MANY KEYS!

Be able to do everything you can do in Amnesia
    take pictures off walls, pull open drawers and cabinet doors
    actually have to grab and pull, not single-press interact key alone
    
Encumbering items slow player slightly for each medium-sized (sword, longgun) item PC has.

Item sizes: 1) tiny (keys, most ammo) - as many as you want, not equippable; 2) small (5 spikes, 3 potions, 1 pistol) - some are stackable, equippable; 3) medium (sword, longgun) - only usable in main hand, slows player and makes more visible the more they have; 4) bulky (spear, chair) - bulky items can't be stowed in inventory. Both hands grasp bulky item...this can include a long weapon like a pitchfork (then used as weapon) or a piece of furniture (bulky item dropped by pressing any hotbar number; reasoning behind all this is so player can't unrealistically carry more than one polearm or other bulky object; large (bookcase, table, body, door) - not equippable, just grab and draggable.

Accessible, have left-hand mouse bind as well; what else? options to not hold keys down? visual impairment mode? (brighter, colorblindness settings?)

Have metric and imperial choice in menu, settings option to disable PC self-talk, menu option to drop or not a lit item when reloading a weapon.

Microphone: blowing sound to blow out candles, yell for compliance ala SWAT 4 (also in some games maybe F or Enter for this.

Some keys are changeable for different authors writing different adventures using this system, some are kept open.

We deliberately choose to allow grabbing items and also picking up items and blowing out candles etc while hands are full. Two reasons: 1) less annoying, 2) IRL, you could still drag a bookcase or something around with one item in each hand.

There's a logic for the mouse buttons in the game. LMB is action/do/thrust/attack and can be used for firing, thrusting a weapon, thrusting forward a light-source or container to fill. RMB is manipulate/rotate so it's for aiming, cutting, moving to ADS, pickup up and dragging, rotating the wrist with some items in hands like to see the back of a photograph or pour or drink from a container. MMB is drop/throw. 4 and 5 buttons reserved for realistic reloading and weapon stuff like pull back the hammer, magazine eject, or whatever else since it can't be assumed everybody has those.



Movement
* WASD - directional movement
* Shift - sprint/dodge (loud, reduces stamina)
* C or LAlt - toggle crouch (offer hold or toggle as option) or perhaps 'tap to crouch, holding goes to prone' (can then be released and tapping or holding the key from prone will stand to a crouch, or perhaps kick while crouched goes prone)?
* Space - jump/mantle (maybe Spacebar more of a juke or lunge, but when sprinting or stationary, it's a jump (and if facing an appropriate surface, a mantle)?)

Inventory
* I or TAB - inventory (and char sheet?) (if just have toolbar, is this even needed? track feats?) (maybe just have this one ESC menu to reduce keys?)
* 1-0 - wield hotbar item in main hand or, if in hand, holsters numbered item from main-hand
* Mousewheel - change hotbar item selected in main-hand
* T - offhand throw if tap, hold to place safely on surface (alt: throw if pointing far, drop item on surface when mouse pointed close by (like Noita)) (option to wind up to throw, tap to drop)
* Middle-click - Main-hand throw if pointing far, drop item on surface when mouse pointed close by (like Noita) (option to wind up to throw, tap to drop)
* H - holster offhand item
* G - (optional) select with empty hand or non-lightsource-carrying hand preferred throwable consumable (G for grenade)
* G (held) - (optional) set hotbar slot for preferred throwable consumable

Off-hand
* E - evoke/engage/execute/eat/empty(into your mouth) offhand item; swing off-hand melee/fire pistol/light bomb/light or douse lantern; context-sensitive, so sometimes may duplicate T for throw as in throwing knives or lit bomb (E to light bomb, E to throw bomb)
(E can be swapped with F below and still feel sensible, meaning left-hand trigger finger will be used to fire)
* Q - cycles through small items in inventory and sets the item to be in the off-hand
* Q (held 1s then released) - swap items between hands

Melee (knife/machete, cut & thrust sword/sabre, cudgel/mace/hatchet, sledgehammer/axe, staff/pitchfork/polearm)
(Moving towards enemy while attacking will lunge, moving back will fade)
(looking a bit right, left, or up of the enemy will put your weapon into a guard on that side)
* Left-click - Thrust (holding it down goes through the full attack; letting go retracts to guard; tapping briefly can be a feint and then hold down the attack on another side) (there will be four thrusts and four cuts which will depend on which direction of the opponent's center the player is looking when they attack)
* Right-click - Cut (as above but slashing motions)
* Right-click held, quickly press Left-click - reversing curve-around-the-guard thrust
* LCtrl - if pressed alone, kick (doors, Sparta, downed enemies stomp), if Right-click is held, then performs a weapon melee (hilt/pommel/butt-strike/bayonet) (or maybe make this LShift - when tapped is kick, when held is sprint; this frees up LCtrl for push-to-talk or something else) (alternatively, F aiming low on doors like Ready or Not, similar thing for enemies?); kicking shortly after an enemy kicks, while facing them, will stop their kick
* R - reverse grip (dagger or similar) - more damage with reverse grip but more parryable, lower range slashes

Firearm (main-hand)
* Left-click - fire
* Right-click - aim (typically just more accurate and slows movement)
* Mouse-thumb - pull back hammer (in optional firearm realism mode)
* R - reloads (or racks pump-shotty or cycles bolt on bolt-action in optional firearm realism mode) - attempts reload of main-hand item first, then offhand? (disallow reloading gun while in left hand or automatically puts main hand item away and reloads?)
* R (held) - shows other ammo types in a radial menu, shows how many you have, lets you unload as well
* Right-click - overrides aim for lever-action guns when no round is chambered to chamber next round (in optional firearm realism mode)

Interface & misc
* F (easily swapped with E if preferred) & Right-click when aiming at interactable at close range - futz with, fumble with (interact) - tap to interact (priority: pickup item, open door/use environment; Hold F to drag body or live enemy or door slowly open or something like furniture to blockade; rapidly tap F (or crouch?) to put out fire on self? (kicking while grabbing furniture knocks it over in the direction player moving) (if hands are free, can grapple enemy, kick to sweep to ground); when picking up an item, item will appear in current slot, if that's empty, otherwise in first free slot (There should be a small icon that appears in the environment on the crosshair when in range, like a little flame for light, a key for padlock, a hand for pickup.) [#193](https://github.com/Mooses2k/SecretHistories/issues/193) and [#194](https://github.com/Mooses2k/SecretHistories/issues/194) for more details
* Z - zap a spell? (spoiler territory) (perhaps do this Knave style and have items akin to spellbooks be required to cast) (perhaps this empties a hand without a light-source and then you click to cast?) - scrolls live here too, not in an inventory slot
* Z (held) - select spell/scroll? possibly slowing down time
* N (tap) - open/close hood of belt-attached lantern
* N (held) - night-vision/darksight
* B (option for tap or held) - binocs, spyglass? (Or blindfold and earplugs? maybe P for that?)
* Tab, M - map & chalk (chalk draws with L-Click, pressing Enter here will write on wall) (maybe R-Click zooms in on map?)
* J - journal, found documents, feats, tiny items, etc
* I - reserved for bigger inventory and character sheet if other adventure authors want that
* Esc - menu (does not pause if multiplayer game) - for when you're having more fun than you can handle
* F11, Alt-Enter - fullscreen / previous windowed mode toggle

OPTIONAL FIREARM REALISM MODE:

Break-open/Cylinder-swing-out Reloading (option for easy reloading with R)
* Mouse-far-thumb – open or close shotgun/cylinder swing out and in/magazine eject
* R - remove spent shells/ejector rod
* E - enter new shells (with speedloader if have) (feat to do two at a time)

Stripper-clip Reloading (option for easy reloading with R)
* R - held to cycle bolt for next shot, tapped to toggle bolt into open/closed position for reloading
* E - set stripper-clip in grooves
* Mouse-far-thumb (held) - when held, presses rounds from stripper-clip into magazine

Pre-swing-out-cylinder Revolver Reloading like the Single Action Army (option for easy reloading with R)
* Mouse-far-thumb – open/close loading cover
* R - remove spent shell
* E - enter new shell
* Q? Q & F? F? V? - rotate cylinder
* V for left weapon's hammer? (many revolvers of the era were single-action, so needed hammer cocked each shot) (initially not needed - Webley is double-action) (in optional firearm realism mode) (conflicts with communication_go)

Lever-action/Tube-magazine Reloading (option for easy reloading with R)
* Mouse-far-thumb (held) - when held, gun is tilted into position
* E - enter new shells

Further info::
* https://github.com/Mooses2k/SecretHistories/issues/193
* https://github.com/Mooses2k/SecretHistories/issues/268


### 5.4 HELP SYSTEM

Systems hints in dialogue and logs
Learn something about the weapons and lore by looking at them; gameplay hints too
