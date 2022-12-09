# Editor Information

Included below is information about the various editors that is not immediately obvious.

Anything that is a teal color is designed to be edited. If the value entered is not valid, the field will flash red and the value will not save. Otherwise, all changes are applied saved automatically.

## Personals

Fields in pokemon personals are able to be right clicked and applied to all mons shown on the screen. For example, you can filter with the search bar and then set all pokemon's type to a certain stat or set all ev yields to 0. 

## Trainers

`Ability Slot` is a 0 indexed value. 0 is ability 1, 1 is ability 2, 2 is the hidden ability. 

`IVs` go from 0-255. After setting an IV you can click on the IV field label to view a list of natures for all possilbe IVs.

`Form` is 0 indexed

`Heal?` determined whether or not the player is healed after battle.

The Item and Moves checkboxes control whether or not the trainer pokemon use custom moves or held items. Moves will default to the latest 4 learnset moves and held items default to nothing.

Autofill Learnset Moves will autofill with the latest up to 4 moves learned by the pokemon at that level. 

## Encounters

`Form` is 0 indexed

You can right click on a season icon to copy it's data to the other seasons.

## Moves

`Effect` adds additional effects to the move. A list of all effects can be seen in Reference_Files/effects.txt

`Effect Category` changes how the AI views the move. The following is a list of all the effect categories.
```
"No Special Effect", "Status Inflicting","Target Stat Changing","Healing",
"Chance to Inflict Status","Raising Target's Stat along Attack",
 "Lowering Target's Stat along Attack","Raise user stats",
"Lifesteal","OHKO","Weather","Safeguard", "Force Switch Out", "Unique Effect"
```

`Status Type` describes what kind of status is applied. The following is a list of status types:
```
"None","Visible","Temporary","Infatuation", "Trapped"
```

`Recoil %` is generally how much % recoil a move causes out of 100. The exceptions are lifesteal moves have a recoil value of 206. Headsmash in bw2 have a recoil value of 32. 

`Animation ID` is the animation file a move uses. This defaults to the move id. Changing this will overwrite the current file to copy the animation file of the id supplied. This will erase the current animation data and is irreversible unless you have a backup or reload the rom. Edits to this value only supported for BW2. 

### Move Expansion

Additional move slots can be added by adjusting expansion_settings.json. This only expands the move and move animation data. You will have to expand the necessary text banks yourself. Settings must be set before loading a rom. Currently only tested on BW2. 

## TMs

Tms edits are by default not exported unless you set output_arm9 in session_settings.json to true

## Items

## Marts

## Grottos

Grottos have different slots that can be randomly chosen to spawn. Rare items, common items, rare pokemon, common pokemon etc.
The odds for these slots can be adjusted by clicking on Edit Odds, on the righthand side search bar.












