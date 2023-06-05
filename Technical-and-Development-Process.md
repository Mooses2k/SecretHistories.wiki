### 7. TECHNICAL

### 7.1. TARGET HARDWARE

* Low-end gaming computer


### 7.2. DEVELOPMENT HARDWARE AND SOFTWARE

Godot, GDScript, GDNative in Rust is planned


### 7.3. NETWORK REQUIREMENTS

Will later be rebuilt with network code during a refactor to Godot 4.


### 7.4. DEVELOPMENT PROCESS

Using Issues tracker in Github
Could use Github Projects board, break into two-week milestones...but it didn't end up like that, Milestones are rough orders of operation.

"We don't use a monolithic GDD that evolves during development, but rather a document that can be used by the team to get up to speed. Then, a few corrections are made to reflect the feedback or ideas of the team during the Game Design phase.
"Once production has started, we no longer update the GDD, all new ideas go straight into the board, some of them prioritized (Priority 1 to 3, being 1 a Must do, 2 a Will do, and 3 a nice to have) and some of them into an "Ideas" column to be evaluated at a later time."

Should tag some Github issues good for first timer

### 7.5 Procedural generation

variety is the objective, not pure random (10,000 bowls of oatmeal problem)

additive methods
    tiles
    grammars
        templating systems for text
        L-Systems for geometry
        replacement grammars (Unexplored)
    distribution
        large stuff often has smaller stuff near it
        footing - when two things intersect, there's some evidence, like dirt at base of tree, trim on walls to ceiling or floor
        'greebling' - adding a bunch of texture or other stuff to stuff
        often just just use a grid and offset a bit
    parametric
    interpretive
    simulations

subtractive
    consider using seeded algorithm and whitelisting/blacklisting
    if you can write an alg to judge quality (rank, don't just throwaway or might never reach acceptable)
    def test for brokenness/connectivity
    have 'search'
        brute force
        hill-climbing (works best with parametric)
            (try to find maps with interesting features like double-stairs, really long stairs, etc)
    answer set solving (Potassco Clingo)
        don't ever try to write a solver for this, just brute force

avoid the 10000 bowls of oatmeal problem
    background can be filler and repetitive
    important stuff has to be characterful, unique (would someone write a fanfic for this generated item?)

MSG for PCG
    allow players to name content like History's name and designation (the seed actually, of the world!); maybe individual rooms, levels, runs
    screenshot tool
    map export tool shows map of what player has seen maybe with annotations
    data structures
        everything is JSON
        A/B test generators
        release generative content safely
        visualize generators

WFC is not magic, it needs input. You might find it very helpful to:
* Draft, on paper, 10-15 different configurations that you're happy with. Or look from other games
* Have a careful look of the patterns and identify rules in the configurations that you created. E.g. "nothing is blocking the door", or "two columns should not be touching each other"
* Figure out and write up the algorithm that applies those rules/patterns
* Run algorithm. If not happy enough, goto 2 and refine further



### PR process - how to contribute
Here is a checklist before PRing, please record this, it's good general practice for any git project:
* Is my code well-commented?
* Did I name everything according to [code style](https://docs.godotengine.org/en/3.5/tutorials/scripting/gdscript/gdscript_styleguide.html)? (when in doubt, look at how other similar things are named)
* Did I use spaces between operators?
* Did I put two newlines between class_name/extends and signals/consts/vars, those are funcs, and between each func, and a single newline at the end?
* Did I prune my PR of changes I didn't intend to push?
* Did I update my local dev from origin and merge dev into my branch and push that before PRing? 


### 7.6 Art standards

2k or 4k textures are okay

I actually don't have the specs on the corner pillars, since they're pretty new and the dev has recently tweaked them. My guess is radius about 0.25m radius
Walls are 1.5m or 3m wide, and 3m tall (more is acceptable in the Archs, Columns project, if needed
Floors are 1.5m x 1.5m or 3m x 3m, arranged so the top of the floor where the character would stand is at origin and if there's any depth, it's below origin no more than 0.05 meters
Walls are 0.15m in from the side of the grid
Ceilings can be anywhere from 2m above the ground to 2.65 (giving a 0.3m clearance to any floor on a level above it)
Doors are adjustable in width. Standard is a single doorframe of 2m x 1m, with a door of about 2m x 0.8m (a little less so physics works)
Those metal grates can just be whatever makes sense when you size it correctly.
Player height is 1.7m
0.3m radius

Oh, for style...
Eventually, most of the dungeon will be made out of the 3x3 sections,  with 1.5m sections being for narrow, smaller corridors, mainly.
Almost every room will be built in 3x3m blocks, so the random gen will basically make sure rooms have an even amount of tiles 1.5m tiles.
Rooms may have pillars in the middle or not, but will always have pillars if >= 9m on at least one side
Just some style info.

so the material idea is something like this: atlas the modular part of the place, generic materials for anything else, and specific textures for specific assets like NPCs or hero assets
if this is it, probably naming it like generic_material
or asset_name
so, generic_darkwood1
generic_rustymetal2
asset_vodkapistol
asset_torch

### 7.6.1 Blender export

About the export settings for the format we are using:

There is a specific way to do stuff. This is the correct material standard to export models with materials:

![image1](https://user-images.githubusercontent.com/50756427/204656920-206a095b-1d21-4b8e-896f-8b532d783dda.png)

We need to compress the ROUGHNESS, METALLIC, and AO into a single image. It looks like this:

![T_DoorSimple1_RoughMetallicAO](https://user-images.githubusercontent.com/50756427/204657051-036bc775-ca3b-467f-949a-2c1bf654ac8d.png)

This is the door image. To do this, in GIMP, create a new file with the size of the texture, go to color > decompose > rgb. It will create another file with red green and blue channels. Blue is METALLIC. If the image uses no metallic, keep it black. GREEN is roughness and RED is AO. Just drag the textures in, and rename then to red green blue, color > compose > rgb.

In this image as no metalic, and no AO:

![image](https://user-images.githubusercontent.com/50756427/204657108-432fc87b-a6f1-4d9e-b5b5-7f11c91eb305.png)

To be fair we don't know if you need to decompose a white image before, maybe just add the layers, and rename then correctly. In Blender, we setup like the image above, that special glTF Settings is just an empty group to plug the AO. The addon will recognize that and export it.

This is the group, literally empty:

![image (1)](https://user-images.githubusercontent.com/50756427/204657131-93e63336-a057-4f0b-87ca-3c77e383caeb.png)


### How to add loot
https://github.com/Mooses2k/SecretHistories/issues/406#issuecomment-1562871508
