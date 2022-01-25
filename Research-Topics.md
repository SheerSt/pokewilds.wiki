
# Network Code Notes

## General networking-code goals and approach
 - Avoid branching logic for separate client/server code.
 - Client/server code should use the same code paths when possible.
   - Avoids maintain and debug two separate methods
   - Avoids visual clutter in the code.
 - I originally had lots of branching logic in v0.1 of the game. It became too burdensome to maintain and visually cluttered.

## "State mirroring" networking approach
Example: Player presses arrow key to move the player. Client sends server the state of that player's PlayerStanding Action to the server. Server syncs that PlayerStanding Action, which checks collision, wild encounters, etc. ie, client isn't able to move through walls or avoid wild encounter checks.

Whenever the state of an Action changes, the field values necessary for the state change are sent to the server. Results in Actions being synced between the client and server. The client has to tell the server when a state sync should occur.

Pros
   - Can see what's happening visually on the server
   - Logically-similar code remains coupled
   - Ensures operations happen while in a legal state

Cons
   - More code being run on server
   - Requires writing more code
   - Server can get into un-recoverable desync states more often

## "Synced Method" networking approach
Example: Client navigates through menus in battle, and eventually decides their turn action. Only the turn action is sent to the server (and not the various menu state-changes in between)

Client executes a method locally, and also sends the method arguments to the server. Useful in menus where state-mirroring would result in lots of network traffic, excess code, and potentially lead to state desync issues.

When using this approach, the game has to keep track of what client actions are legal or not given the current game state. For example, client should not be able to use an item to heal a pokemon in the middle of a battle's turn (can happen easily if care isn't taken).

Pros
   - Less code being run on server
   - State desync is less of an issue
   - Avoids converting some static fields to non-static

Cons
   - Can't see what's happening visually on the server
   - Code decoupled.
   - More code / mental energy required to check that operation was done in a legal state.
   - Requires many code changes. Errors inevitably introduced, lots of debugging.


# Adding localization support (ie allowing contributors to add translations of game text)

## References
 - https://spaio.github.io/libgdx-wiki-on-pages/wiki/internationalization-and-localization
   - Standard practice is to use the bundle / properties file approach. Examples in linked page.

## Notes

 - Will need to support additional characters in text_sheet1_transparent.png
   - Just have contributors add special characters, and add lines to Game.initCharToSprite() etc.
 - I added the method Game.getLocalizedString(). Currently it's used by FieldMove.java (support needs to be added for other enums.)
 - Hard-coded text Strings will need to be replaced with Strings.STRING1, Strings.STRING2 etc (util/Strings.java).
   - Adding this support is a large task. There are 479 instances of `new DisplayText(`, many of them will require hand-crafting the localization string. 
   - I did some napkin math and it might take around 6 cumulative hours just to fix up DisplayText.
 - Contributors would just need to add files like i18n/menuitem_fr.properties (french translation).

# Migrating from Kryonet to Websockets in order to support HTML5
## NOTE - this is finished now.
## References
 - gdx-websockets: https://github.com/MrStahlfelge/gdx-websockets
   - GWT/html5 compatible.
 - gdx-websocket-serialization: https://github.com/MrStahlfelge/gdx-websockets/tree/master/serialization
   - bergice on the libgdx discord uses the manual serializer. According to them it can be more efficient and faster. Will likely need to use down the road.
   - Using the json serializer for now in order to get off the ground.
 - Java-Websocket (used for server websocket code): https://github.com/TooTallNate/Java-WebSocket
 - Example libgdx game using a websocket client (no server code included): https://github.com/lyze237-examples/libGDXNetworkingExample
 - Example Java-Websocket clients and servers. The most helpful ones were ChatClient.java and ChatServer.java: https://github.com/TooTallNate/Java-WebSocket/tree/master/src/main/example
 - Kryonet - https://github.com/EsotericSoftware/kryonet/tree/master/src/com/esotericsoftware/kryonet

## Notes

gdx-websockets works for client-side websockets only. People on the libgdx discord recommended java-websocket for the server side code (should be desktop-compatible). My impression is that doing websockets this way is common for libgdx games.

We will need to migrate away from using Kryo for save file data in order to support html5. It's not compatible with gwt according to members of the libgdx discord.
  - One idea could be to make save files json-based, using gdx-websockets built-in json serialization in order to serialize classes (from what I've seen, it can serialize/deserialize any class).
  - Imo we should leave the Kryo code intact on the desktop build of the game as it can be used to load old save files. That way in order to convert save files, players can load the save file and re-save the file (new save file will be in the json/whatever format)

The gdx-websockets json serializer looks like it could be used to initialize Action chains, if that's needed in the future:
  - Converts between string json and instances.
  - Ex serialized json string: {class:"com.pkmngen.game.Network$Login",playerId:"",color:{r:0.972549,g:0.21960784,b:0.03137255,a:1}}
  - Ex deserialized instance: class com.pkmngen.game.Network$Login



# Tiled features

## Notes
 - The terrain tilesets are hard to set up, took about 30 minutes to do one. Probably could be lowered to ~15 minutes start to finish with practice.
 - The terrain doesn't look right in tiled (aligns to center of grid).
 - Terrains with transparent area seem possible - https://github.com/mapeditor/tiled/issues/1111
   - Requires defining a separate tile layer for the terrain (slight efficiency loss, currently no extra layers are required in Wilds)
 - Tiles treating another tile as the 'same terrain'
   - ex: all house types need to 'snap' together in Wilds
   - Probably possible by 'overloading' a single terrain pattern with multiple values
 - It seems like Tiled doesn't handle texture atlasing for you (would still need to do)
 - The libgdx tiled code on github is pretty simple, may adapt things from that: https://github.com/libgdx/libgdx/tree/master/gdx/src/com/badlogic/gdx/maps/tiled
 - tiled tsx (tileset) loading - https://github.com/libgdx/libgdx/blob/master/gdx/src/com/badlogic/gdx/maps/tiled/BaseTmxMapLoader.java#L555
   - terrain info is loaded from tsx tilesets. I don't see any code to help terrain cells with other cells, likely has to be done outside the game. Code for doing this would have to be written from scratch.

## Potential Refactors
 - Not convinced that cost/benefit of migrating to Tiled is worth it atm.
   - tsx xml data also isn't very pretty.
 - Use SpriteCache for tiles and base off of Tiled's implementation in libgdx: https://github.com/libgdx/libgdx/blob/305be140b7fd6087b92b6ded24564454a1c11f68/gdx/src/com/badlogic/gdx/maps/tiled/renderers/OrthoCachedTiledMapRenderer.java
    - SpriteCache should yield better performance.
    - Use spriteCache.setColor(batch_color) for coloring.
 - Handle Tile properties in Wilds similar to Tiled (ex: <tile-name>.properties)
   - Makes code cleaner and supports tile mods.
   - Properties like isWater, isSolid, ledgeDir, etc.
 - Move terraining info to metadata somehow (ex: <tile-name>.autotile)
   - Could be a png file which masks terrain info similar to Tiled
   - Could potentially just make assumptions of terrain info based in Tile sheet size.
   - Could potentially support multiple terraining types via a property. ex: terrain=house, terrain=fence, etc


# Using SpriteCache to potentially get better performance

## Notes

Branch: SheerSt-spritecache (branched from feat-debugmenu, feat-debugmenu branched from master)

- FPS counter added for testing. Testing conditions:
  - unthrottled fps
  - game scale = 1 (max zoom out)
  - spritecache size 8191 * 2

- Toggling caching on/off on small test map:
  - fps with caching on: ~60
  - fps with caching off: ~40
  - Large performance increase on this map.

- Toggling caching on/off on 'real' test map (default.sav):
  - fps with caching on: ~24
  - fps with caching off: ~20
  - Tiny performance increase. There are lots of Pokemon and eggs on this
   map, majority of time likely spent there.


## Potential Todos:
  - Anytime a tile is modified, game.map.cached needs to be set false in
   order to update the cache (if keeping the spritecache changes).
  - In order to address the 'lots of pokemon/eggs' performance issue, could implement
   load-balanced Actions for Pokemon/eggs.
    - Game only visits each Action every N frames ?
