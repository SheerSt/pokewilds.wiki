**Version 0.9** makes adding new Pokémon possible through the use of a new file, `wilds_data.asm`.
<br>Modifying existing Pokémon is still supported, though extra steps are needed.

**IMPORTANT: THIS GUIDE IS A WIP**

## Biomes

| Code                       | Description   | Spawns (Base Species)  |
| :------------------------- | :------------ | :------- |
| `OCEAN`                    | Water surrounding the island.  | Carvanha  |
| `RIVER`                    | Rivers on the island.  | Magikarp, Poliwag, Goldeen, Remoraid  |
| `BEACH`                    | Coastal area without tides.  | Squirtle, Krabby, Totodile, Shellder, Wooper, Staryu, Marill, Slowpoke, Psyduck, Wingull, Corphish  |
| `TIDAL_BEACH`              | Coastal area with tides.  | Squirtle, Krabby, Totodile, Shellder, Wooper, Staryu, Marill, Slowpoke, Psyduck, Corphish, Octillery, Alolan Raichu, Alolan Exeggutor, Sandygast, Pikipek  |
| `TIDAL_BEACH_WATER`        | Ponds in the tidal beach area.  | Staryu, Squirtle, Mantine, Totodile, Tentacool, Magikarp, Lapras, Alolan Raichu  |
| `TIDAL_BEACH_ROCKS`        | Rock formations in the tidal beach area.  | Corsola, Squirtle, Krabby, Totodile, Shellder, Staryu, Corphish  |
| `TIDAL_BEACH_PLATEAU`      | Tall rock formations in the tidal beach area.  | Corsola, Squirtle, Krabby, Totodile, Shellder, Staryu, Corphish, Wingull  |
| `FOREST`                   | Forest containing large 2x2 trees.  | Oddish, Gloom, Pidgey, Spearow, Taillow, Hoppip, Bulbasaur, Charmander, Chikorita, Paras, Pikachu, Weedle, Caterpie, Spinarak, Ledyba, Hoothoot, Shroomish, Combee  |
| `DEEP_FOREST`              | Middle area of Forest with darker tiles and shaded overlay.  | Zubat, Golbat, Houndour, Murkrow, Nidorina, Nidorino, Scyther, Pinsir, Growlithe, Vulpix, Breloom, Sableye, Ralts, Gastly, Volbeat, Noibat  |
| `FAIRY_FOREST`             | (v0.9 - Visuals TBD) | (v0.9 - Spawns TBD)  |
| `WOODED_LAKE`              | Forest containing tall 1x2 trees and lakes.  | Pidgey, Ledyba, Cutiefly, Hoothoot, Zubat, Paras, Scyther, Pinsir, Spinarak, Murkrow, Chingling, Pichu, Ekans, Oddish, Natu, Taillow, Ralts, Shroomish, Phanpy, Wooper, Yanma, Azurill, Exeggcute, Slowpoke, Poliwag, Farfetch'd, Makuhita  |
| `WOODED_LAKE_WATER`        | Lakes in the wooded lake area.  | Magikarp, Surskit, Lotad, Wooper, Azurill, Goldeen, Buizel  |
| `SAVANNA`                  | Area with yellowish grass and tall 1x2 grass patches.  | Ponyta, Miltank, Tauros, Drowzee, Spearow, Girafarig, Aipom, Doduo, Sentret, Rattata, Yanma, Eevee, Shinx, Chansey, Scyther, Pinsir, Rhyhorn, Nidoran_M, Nidoran_F, Kangaskhan, Phanpy, Natu, Mankey, Mareep, Plusle, Minun  |
| `MOUNTAIN`                 | Raised non-snowy terrain in the middle of the island.  | Rhydon, Rhyhorn, Onix, Machop, Machoke, Cubone, Phanpy, Skarmory, Whismur, Makuhita, Duraludon  |
| `MOUNTAIN_WATER`           | Ponds in the Mountain area.  | Magikarp, Poliwag, Goldeen  |
| `DESERT`                   | Large dry area. | Kangaskhan, Cubone, Numel, Camerupt, Drapion  |
| `SAND_PIT`                 | Knee-deep sand in the Desert area.  | Diglett, Sandile  |
| `OASIS`                    | Small area in Desert containing a pond and an abandoned fossil building.  | Surskit, Poliwag, Lotad, Lombre, Zigzagoon, Sandshrew, Exeggcute  |
| `RUINS_INNER`              | Inside of the Desert Ruins dungeon area.  | Lunatone, Elgyem, Duskull, Sandile, Sandshrew  |
| `RUINS_OUTER`              | Area immediately outside the of Desert Ruins dungeon area with ruined pillars.  | Sigilyph, Natu, Nosepass, Beldum, Metang, Smeargle, Solrock, Bronzor  |
| `GRAVEYARD`                | Area that spawns near Deep Forest containing gravestones and spooky stuff.  | Gastly, Litwick, Murkrow, Drifloon, Misdreavus, Zubat, Chingling, Chimecho, Cubone, Houndour, Hoothoot, Spinarak, Absol, Duskull  |
| `SNOW`                     | Snowy tundra near mountains and the volcano.  | Larvitar, Sneasel, Aron, Swinub, Piloswine, Jynx, Delibird, Snorunt, Riolu, Galaran Darumaka  |
| `VOLCANO`                  | Volcano in the middle of the Mountain area.  | Slugma, Geodude, Charmander, Magmar, Torkoal, Cubone, Koffing, Diglett, Numel, Alolan Marowak  |
| `MANSION`                  | Dungeon that spawns in a random location; themed after the Pokemon Mansion.  | Magmar, Grimer, Rattata, Koffing, Vulpix, Growlithe, Ponyta, Ditto  |
| `RUINED_CITY`              | (v0.9 - Visuals TBD)  | (v0.9 - Spawns TBD)  |
| `REGI_CAVE`                | Dungeon that spawns in a random location; themed Gen 3 Regi caves.  | (None)
| `FOSSIL_LAB`               | Building containing a fossil-reviving machine; found in the Desert Oasis.  | (None)
| `OCEAN_FISHING`            | Encounters while fishing in the Ocean.  | Tentacool, Magikarp, Corsola, Horsea, Qwilfish  |
| `WOODED_LAKE_FISHING`      | Encounters while fishing in Lakes (Wooded Lake area).  | Magikarp, Poliwag, Goldeen, Dratini, Feebas, Corphish  |
| `OASIS_POND`               | Encounters while fishing in Oasis pond.  | Poliwag, Goldeen, Feebas, Remoraid  |
| `SAND_FISHING`             | Encounters while fishing in Desert sand pits.  | Trapinch, Sandile, Gible  |
