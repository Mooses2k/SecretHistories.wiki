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
