These items are work-in-progress and subject to discussion and iteration.

## General To-Dos

 - Better looping points for music tracks.
   - The migration to LWJGL 3 may have fixed this. Testing is needed for Android and HTML5.
   - There is occasionally a noticeable gap in tracks with looping points (e.g., the wild battle theme).
   - This SO post says that there's a way to have seamless looping that also works on Android (code attached): https://stackoverflow.com/questions/29311088/libgdx-android-how-to-loop-background-music-without-the-dreaded-gap.

 - Change night music so that the calmer tracks play when near light sources.
   - Further testing and debugging is needed.

 - Change legendary music track not to be a modern remix.

 - Add warping across islands.

 - Food recipes.

 - Add progression and lore quests.

 - Easier switching between field move users.

 - Flying Pokémon should fly after you.

 - Third floor of the desert ruins is way too dark.

## v0.9.0 Planned Features

 _`E` Essential to be in 0.9.0.<br>_
 _`F` Can be in a future version (0.9.x).<br>_
 _`N` Nice to have, but no promises._

 - `E` **The Pokédex!**
   - Starts empty and the player slowly fills it up with newly discovered information.
   - Displays base stats, height, weight, home biomes, learnset, egg group, field moves, droppable items, and evolution method.
   - Players will be able to choose between the default Pokédex, or a custom Pokédex, in which they can write dex entries.

 - `E` **Support for multiplayer!**
   - Players will be able to host and join worlds hosted by others.
   - Server options include toggleable PvP, safezones, profanity filters, custom dex entries, and text chat.
   - `N` Official server will be hosted by the developers, but anyone can host.
   - Players can be kicked and blacklisted, server-wise, and blocked, client-wise.
   - Multiplayer features include factions, trading, battling other players, and building settlements/cities/towns.
   - Option for default Pokédex, server-wide custom Pokédex, or faction-wide custom Pokédex.

 - `F` **The modding framework!**
   - Players will be able to add fully custom Pokémon, instead of just replacing existing ones.
   - Moddable biomes with encounter tables and tileset.

 - `E` **New content!**
   - New biomes: ruined city, feyland, forever autumn, `N` swamp, and `N` haunt.
   - New legendary events tied to Gen II.
   - `F` Project Regions, a side mode where players can play in the vanilla Gens I-V regions. Available for multiplayer.

 - `E` **New move animations for Gen III+ moves!**
   - Author said they could be used _with credit_.
   - Link: https://github.com/TwitchPlaysPokemon/chattycrystal/blob/master.

 - `E` **Game quality-of-life improvements!**
   - Controller support, with way to select letters when entering text.
   - True fullscreen display.

 - `F` **Miscellaneous additions!**
   - `E` Dawn and dusk become actual period of the day, instead of transitions.
   - World generation options: dawn, day, night, and dusk length, shiny odds, biome rates, biome sizes, breeding rate, creative mode toggle, harvest timer, ghost timer.
   - Initial menu overhaul to support more settings such as the world generation options and key mappings.
   - Auto-updater and versioning.
   - `E` Flocks of flying Pokémon now fly around the map.
   - `E` Support for community game translations by exposing the game's strings.

## Potential Future Features & Ideas

 - Angry Pokémon won't attack the player while they're using Charm nearby.
 - Implement automation into farming. E.g., Pokémon that serve as caretakers, gathering items from other Pokémon.
 - Allow for following Pokémon while using another Pokémon for field moves. Order: Field Mon -> Player -> Follower Mon.
 - Random events, e.g., Wailord washing up on a beach.
 - Ghost towns in the desert biome.
 - Ability to transport water and lava without having to use Dig; e.g., a bucket.
 - Terrain tiles should be more renewable (either by crafting or dropped by Pokémon).
 - Primarina encounters: they're in a tiny landmass (1x1 or 2x2) in the middle of the ocean, and pretend to be friendly. Once the player interacts with them, they attack.
 - Meteor shower event that increases shiny odds temporarily.

## Potential Refactors
 - Refactor player.movingSprites etc so that it just uses TextureRegions
   - Compatible with texture packing that way, less memory, easier and cleaner code.
 - Use libgdx GridPoint2 for any grid-based stuff instead of Vector2 (GridPoint2 has better hash table performance according to libgdx discord members)
 - Parse out the 's and 't sequences whenever converting strings to sprites when displaying text in the UI (apply refractors to the DisplayText class)
 - Consolidate 'tile is solid' checks during Pokemon movement. Many blocks like this can be moved to a method/property
```
if (!leftTile.isSolid && 
    !leftTile.isLedge && 
    !leftTile.nameUpper.contains("gate") &&
    !leftTile.name.contains("door")) {
    ...

Tile temp = Pokemon.this.mapTiles.get(newPos);
if (temp == null ||
    temp.isSolid ||
    temp.isLedge ||
    temp.name.contains("door") || 
    temp.nameUpper.contains("gate") ||
    temp.nameUpper.contains("door") ||
    game.player.position.equals(newPos)) {
```
 - Convert many String to Enums (example: player/pokemon direction facing, Pokemon specie, Tile name, Moves, )
   - When loading from mod/data files can potentially use Enum.valueOf()
 - libGDX viewport refactors (migrate to using the standard libGDX viewports rather than the current custom code)
 - Migrate to supporting TextureAtlas 
   - Reduces number of Texture binds. Optional, would slightly boost performance if done. Also considered to be 'best practice'.
 - Investigative - look into the pros/cons of migrating to Tiled to handle map tiles.
   - Based on my high-level understanding of it, it might be cumbersome for proc-gen because all generated Tiles need to be converted to Tiled's internal format.
   - Handles some things for you, like 'terraining' (snapping tiles together) and tile layering.
 - Ensure there are no more String.toLowerCase() due to issues where characters in other languages are removed from the String.
   - Someone's PC was Turkish and resulted in the removal of the letter 'i' in the game's internal strings.
   - If must use, do toLowerCase(Locale.US)
 - Tile class constructor is has lots of hardcoding
   - Get rid of Tile(String tileName, String nameUpper, Vector2 pos) and start requiring nameUpper in the constructor
   - Move a lot of things to methods, like creating tile dynamic textures (example: puddle texture is dynamically drawn using a puddle texture and the tile texture that the puddle is on top of)
 - Consolidate Route and Tile.biome (and Tile.type())
 - There's a list of things that needs to be set whenever a player moves to a new tile; consolidate that in a method.
 - Move adjacent-touching tile data to some data structure, like Tile.touchingDirs
   - Ex: used by adjustTile to know which tiles should 'snap' together, like fencing. If a fence is touching other fences above and to the right, it needs to store that data). Some Tiles require diagonal directions to be stored.
 - Could consider overhauling proc-gen (tbd)
   - I've gotten feedback that people don't like the 'circular' biomes.
   - Biome edges that aren't basically a straight line are an issue when music constantly switches when moving between. There's also an issue where house types get mixed up when trying to build when biomes are mixed.
   - World sizes tend to vary by a lot with the current proc-gen.
   - The current proc-gen is slow, noise-generation type proc-gen would likely be faster (for example).
   - I've gotten feedback that people would like mountains with more than one volcano.
