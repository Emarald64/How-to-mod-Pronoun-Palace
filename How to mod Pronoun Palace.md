> [!NOTE]
> This guide assumes that you know how to use Godot and code in GDScript. If not, go learn here https://docs.godotengine.org/en/stable/getting_started/introduction/index.html

# Decompile the game

Download Godot RE tools: https://github.com/GDRETools/gdsdecomp/releases

Select Recover Project and select the Pronoun Palace.exe / .86_64 / .app  
Then select where you want to save to project

Import the project into Godot editor. Go to the asset store and install the `GodotSteam GDExtension`. The game should now be able to run in the editor.

# Making a mod

Come up with a mod id, preferably in snake_case. Whenever I say mod_id, replace with your mod id.

Make the folder `res://mods/mod_id`(your mod folder).

## Mod Packer

Copy the script `res://source/autoload/mod_loader/mod_packer.gd` your mod folder.
This script is the mod packer which packs all the files your mod needs into a .pck file the game can load.
To run it, press ctrl+shift+x or press File->Run

## mod.json

Your mod's mod.json file is stored in your mod's mod pack folder at `res://mod_packs/mod_id/mod.json`. This file tells the mod loader what your mod id is and what .pck files to load. Assuming you are only loading one pck file with the same name as your mod, this is what it should look like:

```
{
    "id": "mod_id",
    "packs":[
        {
            "path":"mod_id.pck",
            "override":true
        }
    ]
}
```

## Mod Scene & Mod Script

> [!NOTE]
> For mods which just replace scripts or assets, having a mod script is not necessary. Howerver, overwriting scripts doesn't work for all scripts outside of the editor and you shouldn't post large amounts of the the game's code.

Create a scene at `res://mods/mod_id/mod.tscn` with a Node and attach a new script at `res://mods/mod_id/mod.gd` (the mod script) and attach it to the mod scene. The mod script must extend `Mod`.

The mod scene gets instantiated by the mod loader after all mods are loaded and if you have a `_ready` function in your mod script, it will be called.

## Overrides

You can override the existing game's resources by creating files in `res://mods/mod_id/overrides`

There are some issues with overriding some files:
- Overriding the main menu scene or anything in it requires reloading the main menu
- Overriding a script with a global class in it may behave strangely or crash the game
- If a resource is preloaded, it won't change when overrided

## Strings files

Strings files are stored in the `res://strings` directory. They form a sort of virtual filesystem for text in the game. This is the first few lines of `res://strings/menu.txt`
```
:main:
	:play:
		Play

	:phonebook:
		Phonebook
```

For example, the "Play" text on the title sceen is stored at menu/main/play

You can add mod specific strings by creating files in `res://mods/mod_id/strings`. The path for mod strings starts with /mod/mod_id

To modify existing strings or create strings in the main game's strings folder, can make strings files in `res://mods/mod_id/overrides/strings`

## Adding custom spells

1. In your mod script add the get_spell_ids function to return an array of spells that your mod adds with the mod id prepended like this: `mod_id:spell_id`
2. In your mod script add the get_spell_pool function to return the weight of all spells based on the spell catagory. An easy way to do this is the following:
```
const spell_catagories={
    SPELL_CATEGORY.SUPPORT:[
        "mod_id:support_spell"
    ],
    SPELL_CATEGORY.DEFENSIVE:[
        "mod_id:defense_spell"
    ],
    SPELL_CATEGORY.OFFENSIVE:[
        "mod_id:puzzle_spell"
    ],
}

const spell_pool={
    "mod_id:support_spell":1.0,
    "mod_id:defense_spell":0.5,
     "mod_id:puzzle_spell":0.75,
}
func get_spell_pool(category: String = "") -> Dictionary[String, float]:
	return SpellData.get_filtered_spell_pool(spell_pool, spell_catagories[category])
```
3. Create the script for your spell in `res://mods/mod_id/source/spells/spell_id.gd`. This file name should not have the mod id at the start of it. The spell script should extend Spell or TileSelectSpell. You can look at the vanilla spells for examples of how a spell script works.
4. Create the strings file for your spell in `res://mods/mod_id/strings/spell/spell_id.txt`. This file name should not have the mod id at the start of it.  
Here's a template for a spell's strings
```
:name:
	Spell Name

:description:
	Longer description shown when hovering over the spell 

:label:
	Simple discription of effects. Often 3 words or less

:charge_characters:
	o
or
:charge_category:
	one of: common, uncommon, rare, unlimited (no charge requirement), limited (doesn't recharge), auto (recharges after submitting)

:max_charge:
	2

optional:
:flags:
	removes_word discharge_on_load (id of a character if its a character spell)
```

To test your spell in game, you can give it to yourself by opening the dev console with `\`` and entering `spell mod_id:spell_id`

# Testing mods

## Testing you mods run in editor

You can add a .authoring file to your mod's folder to prevent the .pck for your mod from being loaded

## Testing in the release version of the game

Copy folders for the mods you want to test from the `res://mod_packs` folder to a mods folder next to the steam version's executible  
```
.../steamapps/commom/Pronoun Palace
| Pronoun Palace.exe / x86_64
| mods
| | mod_id
| | | mod.json
| | | mod_id.pck
```

The steam version of the game does not output to console but you can find the logs at:  
Windoes: %APPDATA%/Pronoun Palace/logs/godot.log
MacOS: ~/Library/Application Support/Pronoun Palace/logs/godot.log
Linux: ~/.local/share/Pronoun Palace/logs/godot.log

Some messages might not be saved to the log until you close the game
