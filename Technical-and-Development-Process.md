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

### 7.6 Blender export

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

