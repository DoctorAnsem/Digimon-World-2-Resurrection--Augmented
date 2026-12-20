# Digimon World 2 Resurrection: Augmented

Resurrection refactors the experience of the original Digimon World 2, breathing new life into it through as non-intrusively and non-destructively as possible, whilst still striving to resolve the problems and grievances of the original game, as well as expand the experience to new heights.

This is done via the following core design philosophies:

- Altered damage calculation to emphasize more strategic solutions and preservation tactics instead of spam
- Redesigned all boss battles to be more complex and offer a challenge that will encourage strategic thinking
- Experience rewards scaled in a way that grinding will be a bit more rewarding the more you progress through the game
- Evolutions and DNA tables adjusted and expanded in a way that you have less chances of getting stuck with certain bloodlines, providing a more engaging constant change
- Retranslated and localized names, terms and much of the dialogue in the game so that original Japanese meanings are better preserved, and characters have more diverse speech patterns that flow more naturally
- Digimon skills rebalanced and reworked completely to offer and encourage more versatile builds
- Restored some cut content such as unused Digimon and skills, and reimagined concepts that there were only tiny traces of left in the files

## In-depth feature list of Resurrection: Augmented
### Global
- Countless script fixes and improvements that resolve issues in the vanilla game and set up the framework for a more coherent storytelling flow
	- Coliseum tournaments are now more integrated into the storyline, although only loosely enforced
	- Implemented a "Digimon Hunter" who will sell the player some gimmicky special Digimon throughout the game
	- Re-imagined and programmed in story bosses that had IDs and story flags once reserved for them, but had been deprecated from the game in all other aspects
	- Added an entirely new set of post-game content with its own challenges and twists, including two new mini-dungeons
- Full game-length cleanup and rewrite of dialogue text, with a lot of thorough retranslation
	- Character speech patterns have been properly analyzed and recreated in English, reducing robotic dialogue
	- An omnipresent overarching plot is now part of the story, making individual "antagonist of the week" missions flow more naturally into one another
	- Extended the story to wrap around the post-game, delivering the last major plot twists and revelations
- Visual overhaul of the menus and battle HUD to add some color and decor
- Digimon befriending is now more fair towards the player
	- Adjusted Digimon befriending rates: large heart will now always guarantee a Digimon offering to join
	- Gifts now have a safe buffer for random acceptance rate - first 3 gifts are guaranteed, gently stepping down after

### City
- Fixed the bug where a Digimon from the Server could be deleted, if a Digimon Trade was done with less than 3 Digimon in the Digi-Beetle
- Tournament item prizes have been slightly improved, and each tournament now also has a monetary prize
- Improved the handling of how Chip items work:
	- Stat increase chips are no longer RNG-based; they simply increment stat by 10 (HP & MP) or 3 (ATK, DEF, SPD)
	- EXP Chips will now grant EXP equal to what the next level requires, with safety checks against wasteful uses

### Battle
- Overhauled battle damage calculation across the board:
	- Type advantages decreased from 20% to 5%
	- Elemental advantages increased from 20% to 50%
	- Tile bonuses increased from 20% to 30%
	- Buffs and debuffs now shift a stat by only 10% each time, capping at +-50%
	- Buffs and debuffs are now correctly removed by skills that reset them
	- Ray Cannon (R Cannon) reworked to stack with other (de)buffs 
	- Ray Cannon's level determines the temporary (de)buff's strength: each level is another 10% to the initial 20% at Lv1
	- Z Cannon respects the new damage calculation, and it has been mildly buffed
- Damage messages will now communicate elemental advantages or disadvantages with "Critical" and "Reduced" respectively
- Added new "common" Digimon techniques to have a more sensible pool for enemies
- Added new secondary techniques to some specific Digimon who did not have fitting attack techniques before
- Shuffled Digimon around between encounters so they fit better together thematically
- Added new special battle backgrounds and reskinned the default ones
- Improved the visual effects for a number of techs
- Enemy AI now acknowledges their MP pools to determine if an action is allowed, and will Guard to recover MP if not
- Running Away is now disabled from the menu directly during boss fights
- Poison damage now scales instead of being a flat +10: it can now range from 5 to 25 and depends on the target's maxHP
- Demotivation now rolls a 50% chance to skip an action, so that enemies are now affected as well
- Several skills causing Demotivation were hard coded to always fail against bosses. This oppression has been removed
- Venom Infusion's original function has been restored and its game crashing bug has been fully resolved
- Confused Digimon will now blindly attack anyone, friend or foe
- Attached Elemental powers and Status effects will now be protected to at least apply for a single turn
- Attached Status effect inflicting powers have a 25% chance to wear off instead of 33%
- Attached Elemental powers have a 20% chance to wear off instead of 33%
- Fixed the "Dead Interrupt" bug that would allow defeated Digimon to still use their Interrupt from the grave
- Cleaned, rewrote and implemented many popup messages to communicate effects to the player even better
- Implemented experimental file system that should considerably cut down on load times on all platforms
- Implemented experimental restructure of the Interrupt system:
	- Player can no longer predict the outcome of an enemy attack by abusing Interrupt display (target will still be shown)
	- Interrupts will no longer re-roll status events that were already determined during the initial attack
	- Interrupts are now susceptible to status effects the same as everything else
	- Interrupts will no longer skip the possibility of a status wearing off
- The player Digi-Line "leader" (B1) will now always stand in the center position in battle


### Soundtrack
- Added many new music tracks and variations so that you no longer have to hear the same tracks over and over again for 120 hours
	- Audio packs are now stitched together more thematically-aware, eg. File Island uses many tracks from Digimon World, or otherwise remixed tracks with Digimon World instruments, in a single location
	- Improved stereo image and instrument balance of some original Digimon World 2 soundtracks

### Dungeon Crawling
- Added a few more dungeon skins, and shuffled the old ones around
- Rearranged encounters on File Island to be much more fitting to their locales
- Fixed some silly wild movements from vanilla game (sticking to inappropriate specialty tiles, mainly)
- Trap reveal chances per sensor level have been boosted so that 95% instead of 80% of the traps matching current sensor level will be revealed
- Return Bugs will now always exit the Digi-Beetle after dumping one Digimon
- BIT Bugs are slightly more impactful in how much they eat per step
- Energy Bugs are more impactful in their energy consumption at higher levels
- Slightly better loot on special floors and endgame dungeons
- Created some new pathways to some special floors, so you get to pick your poison
- Relocated dungeons on the overworld map so they don't feel so random/uninspired


## INSTRUCTIONS:

You will require a 100% unmodified Digimon World 2 (USA) ROM. For legal reasons, such will not be distributed with this mod, nor will you receive any support in obtaining one - that responsibility is entirely on you, the end user.
Once you have the ROM, use Delta Patcher or any suitable alternative to apply the .xdelta patch provided. This will patch your vanilla Digimon World 2 into Digimon World 2 Resurrection.

The mod has been developed with Duckstation as the medium, with specific enhancement settings - images will be provided as to which. This will be the reference point for "optimal" experience. For the more technologically adept user, these recommendations are to set the emulated CPU clock to 400%, and CD-ROM Read/Seek speeds to their maximum.



## CREDITS:

Ansem
- Project author, designer and main developer
- Artist & Writer
- Soundtrack design/programming

ThirstyWraith
- A friend, a comrade, and beyond any doubt an invaluable asset to this project
- Decompiling and clean-up work, code rewrites, insights, major reprogramming tasks
- Creation of many specialized tools allowing the project to advance at a steady pace

Grensuingo
- Insights and reference

Remy, Luminaires, Acemon33
- Tools and Resources


## DISCLAIMERS:

This project and its components are provided as-is and not to be picked apart and distributed in other mods, nor modified by said process in turn. The authors of this project and otherwise fully reserve the rights to determine at their own discretion whether such derivative works are allowed, and herein let it be said that they are disallowed unless explicitly stated otherwise by the concerned parties.

AI Usage:
This project was indirectly assisted by LLMs for auxiliary tasks such as proofreading, retranslation, code review, and decompilation. 
No part of Resurrection: Augmented was generated, slopped up, or directly modified by AI. The experimental fixes to the Interrupt system teeter on the edge of this statement, but we have carefully examined and tested its functions and adjusted them as needed.
At time of release, Resurrection: Augmented stands as likely the last ever mod of Digimon World 2 that was handcrafted.