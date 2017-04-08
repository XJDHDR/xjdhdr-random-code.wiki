- Mod name - Plugin Resources
- Latest version - 1.000
- Last updated - 21 March 2011
- Download location - [http://www.nexusmods.com/oblivion/mods/37684](http://www.nexusmods.com/oblivion/mods/37684)
- [Nexus Mods comments thread](https://forums.nexusmods.com/index.php?showtopic=315680)
- [Bethesda forums topic](http://forums.bethsoft.com/index.php?/topic/1174969-relzplugin-resources/)

Description
===========

Provides a library of pre-created records for modders to use. This allows their mods to be mergeable into Wrye Bash's Bashed Patch, thus saving ESP slots for the end user.

Details
=======

This mod provides a library of pre-created records for modders to use. This allows their mods to be mergeable into Wrye Bash's Bashed Patch, thus saving ESP slots for the end user.

Modders:
========

All you have to do is load your new mods into the Construction Set with Plugin Resources.esm loaded then ensure that every record needed by your mod is created from a modified version of a record provided by PluginResources.esm and this will allow your mod to be merged into the Bashed Patch.

What are the Rules?
===================

1. You can only use records from my ESM that have been assigned for your mod. The reason for this is so that you don't use a record that someone else is using in their mod, which would cause overwrites and conflicts if an end-user used the two mods together.

2. Your finished mod must be mergable in Wrye Bash. If it isn't, you are simply making your mod dependent on another mod for no good reason.

3. Each plugin you create must use separate records from each other. This is to prevent plugins from overwriting each others' records if a user installs two or more conflicting plugins simultaneously. The only exceptions are for plugins that users need to choose between and are not supposed to install more than one OR if overwriting a record is what you are trying to accomplish.

So how do I get a record assigned to my mod?
============================================

Each listed record below has a link to a wiki page on this wiki. The wiki page you visit will have a list of records present in the Plugin Resources ESM and whether or not they are available. To assign a record to your mod, simply edit the Wiki page so that the needed records are listed as being used by your mod. It would also be appreciated if you inform me that you are claiming records for your mod. Then you can and should change the Editor ID for the claimed records to something more appropriate for your mod. After that, simply modify the claimed records to suit your purposes

At the moment, you can use the following records in the ESM without any problems:
- [[Activator|Plugin Resources: Activator]]
- [[AI Package|Plugin Resources: AI Package]]
- [[Alchemical Apparatus|Plugin Resources: Alchemical Apparatus]]
- [[Ammunition|Plugin Resources: Ammunition]]
- [[Armor|Plugin Resources: Armor]]
- [[Book|Plugin Resources: Book]]
- [[Climate|Plugin Resources: Climate]]
- [[Clothing|Plugin Resources: Clothing]]
- [[Combat Style|Plugin Resources: Combat Style]]
- [[Container|Plugin Resources: Container]]
- [[Creature|Plugin Resources: Creature]]
- [[Door|Plugin Resources: Door]]
- [[Effect Shader|Plugin Resources: Effect Shader]]
- [[Enchantment|Plugin Resources: Enchantment]]
- [[Eyes|Plugin Resources: Eyes]]
- [[Faction|Plugin Resources: Faction]]
- [[Flora|Plugin Resources: Flora]]
- [[Furniture|Plugin Resources: Furniture]]
- [[Global|Plugin Resources: Global]]
- [[Grass|Plugin Resources: Grass]]
- [[Hair|Plugin Resources: Hair]]
- [[Ingredient|Plugin Resources: Ingredient]]
- [[Key|Plugin Resources: Key]]
- [[Light|Plugin Resources: Light]]
- [[Load Screen|Plugin Resources: Load Screen]]
- [[Landscape Texture|Plugin Resources: Landscape Texture]]
- [[Leveled Creature|Plugin Resources: Leveled Creature]]
- [[Leveled Item|Plugin Resources: Leveled Item]]
- [[Leveled Spell|Plugin Resources: Leveled Spell]]
- [[Misc. Item|Plugin Resources: Misc Item]]
- [[Potion|Plugin Resources: Potion]]
- [[Quest|Plugin Resources: Quest]]
- [[Race|Plugin Resources: Race]]
- [[Script|Plugin Resources: Script]]
- [[Sigil Stone|Plugin Resources: Sigil Stone]]
- [[Soul Gem|Plugin Resources: Soul Gem]]
- [[Sound|Plugin Resources: Sound]]
- [[Spell|Plugin Resources: Spell]]
- [[Static|Plugin Resources: Static]]
- [[Subspace|Plugin Resources: Subspace]]
- [[Tree|Plugin Resources: Tree]]
- [[Water|Plugin Resources: Water]]
- [[Weapon|Plugin Resources: Weapon]]
- [[Weather|Plugin Resources: Weather]]





The following are also provided, but there are some caveats:

| Record type                | Caveat                                        |
|----------------------------|-----------------------------------------------|
| [[Conversation Topic|Plugin Resources: Conversation Topic]] | Conversation Topics can only be merged into the Bashed Patch if CBash is enabled. Since this is still a beta and disabled by default, most end-users won't have it enabled. <br>The Editor ID for Conversation Topics can only be changed using TES4Edit. |
| [[Dialog Topic|Plugin Resources: Dialog Topic]] | Same as Conversation Topics. |
| [[Cell|Plugin Resources: Cell]] | There are none available by default in the ESM. These have to be specifically requested. The reason is because after you create a new cell, you will have to place some objects in the cell. The problem with doing this is that each object placement is regarded by Wrye Bash as a new reference record and will refuse to merge it into the Bashed Patch. The solution then is to request a new cell and state how many objects you intend to place into the cell. I will then create a new cell with the required number of placeholder references which you then use the CS's Search and Replace function on. <br>Cell edits can only be merged into the Bashed Patch if CBash is enabled. Since this is still a beta and disabled by default, most end-users won't have it enabled. | 
| [[Non-Player Character|Plugin Resources: NPC]] | If you open an NPC record that you are not going to use, don't click on "OK". This saves the NPC record in your plugin as a dirty edit with only the "Class" parameter modified. |


The following are not provided and won't be provided until the conditions noted are met:

| Record type                | Reason                                        |
|----------------------------|-----------------------------------------------|
| Animated Object | My attempts to create Animated Object records causes my CS to crash. If there is a demand for these and the cause of my crashes is found, I will make some blank records. |
| Birthsign | All blank birth signs created by my ESM will appear in the Birth signs menu when the player is creating their new character. I will not create blank Birth sign records unless either I am wrong or there is a way to hide blank birth signs. |
| Class | Same as Birth signs. |
| Game Setting | The game won't recognize any new settings created by my ESM unless someone hacks Oblivion in such a way that new settings can be recognized. Additionally, Game Setting changes can only be merged into the Bashed Patch if CBash is enabled. |
| Idle Animation | Probably more trouble than it's worth. |
| Region | Haven't really investigated this but it's probably associated with worldspaces. |
| Skill | The game won't recognise any new skills created by my ESM unless someone hacks Oblivion in such a way that new skills can be recognised. |
| Worldspace | Worldspace edits are only mergable if CBash is enabled. Also, any new objects placed in the worldspace is a new reference, so I would have to custom create blank worldspaces with reference placeholders. Nah, I think interior cells are bad enough. |

What if I'm trying to claim a record at the same time as someone else?
======================================================================

Whoever gets their edit in first wins (IE gets the record).

What if there aren't enough available records for my mod?
=========================================================

Simply send me a message requesting some more and I will release an updated ESM with more blank records.

History
=======

1.000, 2011/03/21 - Initial release.

Incompatibility
===============

None.

Known Issues or Bugs
====================

None.

Requirements
============

None

Credits
=======

My thanks goes to:

- God for creating us all.
- Bethesda for creating Oblivion.
- Nexus Mods for the a one-stop-shop resource for authors and players.
- LHammonds for the Readme Generator this readme was based on.