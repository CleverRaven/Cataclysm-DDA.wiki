## Adding a new sprite
A sprite is an image representing an entity in the game. The things that can have sprites are: monsters, items, vehicle parts, terrain or furnitures, the player character and NPCs, wielded items and worn cloth, overlays for mutations and CBMs, overlays for effects on creatures, and special fx like weather, projectiles, exlosions etc.

Most tilsets currently included with the game are managed on the [Ultica repository](https://github.com/I-am-Erk/CDDA-Tilesets), if you want to contribute one or several new sprites you will need to either make a Pull Request there or go to the [Ultica Discord](https://discord.gg/VVv7AcS) and upload your sprite there if you don't want to deal with github.
`BrownLikeBears`, `MShockXotto+`,`Neodays`, `Retrodays` and `Ultica` are all hosted on the [Ultica repository](https://github.com/I-am-Erk/CDDA-Tilesets) in their `decomposed` form, *ie* as a collection of individual sprite associated with their respective json files.

To add a new sprite to a `decomposed` tileset you need the sprite as a `.png` and a `.json` file which is basically a text file containing the information about what the sprite is supposed to represent in game.

**Exemple**
To add a new monster to `BrownLikeBears` for exemple you would make a 20x20 (because that's the sprite size the tileset uses) sprite of your new monster `new_montser.png` and a json file with the approriate information.
```json
{
    "id": "mon_cat",                        // the `id` of the game entity represented by this sprite
    "fg": "new_monster",                    // the name of the sprite file taht will be displayed at the foreground
    "bg": "shadow_bg_1",                    // (Optional) the name of the sprite file that will be displayed at the background
    "rotates": false                        // true for things that rotate like vehicle parts
}
```

For simplicity's sake it is possible to skip making a json file and directly name the `.png` file with the `id` of the entity they represent. So in this exemple it would be `mon_cat.png` instead of new_monster.png.
For more details on json syntaxe for sprites see `tile_entry` in [TILESET.md](https://github.com/CleverRaven/Cataclysm-DDA/blob/master/doc/TILESET.md) 

## Adding a new tileset
To build an entierly new tileset you can either use our python script [compose.py](https://github.com/CleverRaven/Cataclysm-DDA/blob/master/tools/gfx_tools/compose.py) to compose a tileset from a collection of individual sprite.
For more detailed information see [TILESET.md](https://github.com/CleverRaven/Cataclysm-DDA/blob/master/doc/TILESET.md) 