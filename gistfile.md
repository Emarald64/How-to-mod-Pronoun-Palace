> [!NOTE]
> This guide assumes that you know how to use Godot and code in GDScript. If not, go learn here https://docs.godotengine.org/en/stable/getting_started/introduction/index.html

# Decompile the game

Download Godot RE tools: https://github.com/GDRETools/gdsdecomp/releases

Select Recover Project and select the Pronoun Palace.exe / .86_64 / .app  
Then select where you want to save to project

Import the project into Godot editor. Go to the asset store and install the `GodotSteam GDExtension`. The game should now be able to run in the editor.

# Making a mod

Come up with a mod id, preferably in snake_case. Whenever I say mod_id, replace with your mod id.

Make the folders `res://mods/mod_id`(your mod folder)  and `res://mod_packs/mod_id`(your mod pack folder).

## Mod Packer

Copy the script `res://source/autoload/mod_loader/mod_packer.gd` your mod folder.
This script is the mod packer which packs all the files your mod needs into a .pck file the game can load.
When you add files to your mod, to pack them, you need to put them in the files array.

Edit line 12, the line that says `packer.pck_start("pack.pck")`, replacing `pack.pck` with `res://mod_packs/mod_id/mod_id.pck`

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
> For mods which just replace scripts or assets, having a mod script is not necessary. Howerver, overwriting scripts doesn't work for all scripts outside of the editor and posting large amounts of the the game's code is not a nice thing to do to the developers.

Create a scene at `res://mods/mod_id/mod.tscn` and attach a new script at `res://mods/mod_id/mod.gd` (the mod script) and attach it to the mod scene. The mod script must extend `Mod`.

The mod scene gets instantiated by the mod loader after all mods are loaded and if you have a `_ready` function in your mod script, it will be called.

## Strings files

> [!NOTE]
> Strings files require tabs for indentation which the Godot editor by default replaces with spaces. I recomend using an external editor or strings files

Strings files are stored in the `res://strings` directory. They form a sort of virtual filesystem for text in the game. This is the first few lines of `res://strings/menu.txt`
```
:main:
	:play:
		Play

	:phonebook:
		Phonebook
```

For example, the "Play" text on the title sceen is stored at menu/main/play

You can add new entries, but not replace them, by creating files in folders with names matching the strings file names. For example if I wanted to create the string entry: menu/main/mods, I would create the file `res://strings/menu/main.txt` with the following content
```
:mods:
	Mods
```

To replace any string entries that already exist, you have to override the whole file

# Testing mods

## Testing you mods run in editor

I usually comment out line #17 of `res://source/autoload/mod_loader.gd` (`load_mod_packs()`) or edit my mod.json while testing in the editor, replacing "packs" with "\_packs", so the game uses the scripts and resources I just wrote instead on the ones I last packed.

If you comment out `load_mod_packs()`, the game still required the .pck to be there, even though it won't load it. ALso, if you are using other mod's .pck files steam of their source, they won't be loaded

If you edit your mod's mod.json, you will have to make sure to fix it before testing in the steam version of the game, or releaseing your mod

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