# Migrating from Kryonet to Websockets in order to support HTML5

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

