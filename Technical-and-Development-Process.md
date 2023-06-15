### 7. TECHNICAL

### 7.1. TARGET HARDWARE

* Low-end gaming computer


### 7.2. DEVELOPMENT HARDWARE AND SOFTWARE

Godot, GDScript, GDNative in Rust is planned, specifically for Rapier Physics integration.

Game is currently on Godot 3.5 and will move to Godot 4 after a pre-alpha demo release.


### 7.3. NETWORK REQUIREMENTS

Will later be rebuilt with network code during or after a refactor to Godot 4.


### 7.4. DEVELOPMENT PROCESS

Story, enemies, and some secret design done in text files and released as we build it. Most of the design notes in the Github wiki (that you're reading) and using Issues by Milestone here in Github. The milestones are most like projects and we could use Github Projects board...but it didn't end up like that. Milestones are currently the rough order of progress.

#### Pull Request process - how to contribute
Here is a checklist before PRing. Please take note of this, it's good general practice for any git project.

If you're a beginner with git, feel free to [join our Discord server](https://discord.gg/5SWfAWd3rg) to get help.

If you'd like to make a one-off art contribution, like a model, sound effect, or piece of music, feel free to just post it to our Discord server with a license file. Compatible art licenses for us are CC0, CC-BY, and CC-BY-SA and their equivalents.

If you'd like to work with the project on a deeper level, you will use need to use git (there are many good GUIs for it) and download the project's files to your computer. This is a pretty good guide on [how this works](https://dev.to/codesphere/how-to-start-contributing-to-open-source-projects-on-github-534n). Here's an overview of the steps:
* Fork the project
* Clone to your computer
* Checkout dev
* Create a new branch named after the issue or feature you're working on
* Make awesome stuff
* Test it
* Test any related things you might have affected
* Is your code well-commented?
* Did you name everything according to [code style](https://docs.godotengine.org/en/3.5/tutorials/scripting/gdscript/gdscript_styleguide.html)? When in doubt, look at how other similar things are named in the project. It's especially important to use snake_case and no capitals or special characters in filenames.
* Did you use spaces between operators (a + b not a+b)?
* Did you put two newlines between class_name/extend and signals/consts/vars? How about two newlines between those and funcs, and between each func, and a single newline at the end?
* Did you prune each of your commits of unwanted changes before committing so you don't end up PRing changes you didn't intend to make?
* Did you update your local dev from origin and merge dev into your branch and push that before PRing? 
* Great! Pull Request when you have a draft or think you're done. Someone with merge permissions will review it shortly. If you like, you can [join our Discord](https://discord.gg/5SWfAWd3rg) and let us know you've made a PR as well.
* That's it for now! Take a break or start on another improvement.
* You'll either see your PR accepted and merged or we'll come back at ya with any changes we'd like to see before we can merge it. It's a discussion, so if you have reasons why you think the way you did it is better, tell us.
* If you're on our Discord and this is your first contribution, let us know and we'll give you Contributor status. You're part of the team! :) Let's make some memories...


### 7.5 Procedural generation

The crypts dungeon is based on work by [Vazgriz](https://vazgriz.com/119/procedurally-generated-dungeons/). We intend to use other algorithms as well in the future for dungeon gen.

We will be doing procedural room decoration too. Some examples of software that do this are Dungeon Alchemist, Houdini, and Shadows of Doubt.

Variety is the objective, not pure random (10,000 bowls of oatmeal problem). We want to avoid art fatigue.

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
