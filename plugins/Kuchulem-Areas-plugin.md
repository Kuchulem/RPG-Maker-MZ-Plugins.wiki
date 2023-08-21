
```
Name      Kuchulem_Areas
Version   1.0.0
File      Kuchulem_Areas.js
```

The areas plugin allows the maker to define rectangular areas in a map.

It relies on a database JSON file to be included in the `data` folder of your
game.

Appart from coordinates and size an area is defined by a name. That name can be
shared accross multiple areas to define a larger _meta area_ with a more complex shape.

Areas have no particular behaviour but are used in other plugins and provides
commands to be used in events.

## Usage

This plugins provides commands and methods to be used both in the editor or in other plugins.

### Dependencies

This plugins requires the following plugins :
- [Kuchulem_Base]
- [Kuchulem_ArrayExtensions]
- [Kuchulem_Events]

### Add the plugin

1. Copy the `Kuchulem_Areas.js` file in the `js/plugins` directory of your project.
2. Create a `Areas.json` file, more information [here](#data-file)
3. In the RPG Maker MZ editor, open the plugin manager, double-clic on an empty line and fetch the `Kuchulem_Areas` plugins

### Data file

This plugin relies on a data file `Areas.json`. You will have to 
create it and add it to the `data` directory of your project (where are located the RMMZ JSON data files).

#### Structure

That data file contains a list (array) of objects representing a room 
definition.

```json
[ // starts the list
    {  // starts definition of room with ID 1
        "id": 1, 
        "mapId": 9, 
        "name": "Corridor", 
        "x": 0, 
        "y": 0, 
        "width": 15, 
        "height": 6
    }, // ends definition starts room with ID 1
    ...
] // ends the list
```

#### About JSON data structure

> If you are already familiar to JSON structure let's jump to
> [Data file structure](#data-file-structure)

The present data file is an __array__ JSON file, it starts with `[` and ends 
with `]`. In JSON format this means it contains an array. Each element is 
separated by a coma (`,`). ie:

```
[ element1, element2, element3, ... ]
```

> A JSON file may also be an __object__ JSON file, meaning it contains a single
> object (see below for information about JSON objects)

Each element for this data file is an object definition. It starts with `{`
and ends with `}`. Its is also composed of key / value pairs in the form
`"key": "value"` separated with a coma (`,`). An `object` is the description 
of an a real life (or in-game) structure with properties (`keys`) and 
associated values (`values`). ie:

```json
{
    "key1": "value1",
    "key2": "value2",
    ...
}
```

The value can be a string delimited by `"` (ie: `"some string value"`), a number
without delimiter (`0`, `3.14`), an array delimited bu `[` and `]` yr an object
delimited by `{` and `}`.

#### Data file structure

The `Areas.json` data file is an array of area definition objects. ie :

```json
[ // starts the list
    {  // starts definition of room with ID 1
        "id": 1, 
        "mapId": 9, 
        "name": "Corridor", 
        "x": 0, 
        "y": 0, 
        "width": 15, 
        "height": 6
    }, // ends definition starts room with ID 1
    {  // starts definition of room with ID 1
        "id": 2, 
        "mapId": 9, 
        "name": "Corridor", 
        "x": 10, 
        "y": 6, 
        "width": 5, 
        "height": 8
    }, // ends definition starts room with ID 2
    {  // starts definition of room with ID 1
        "id": 3, 
        "mapId": 9, 
        "name": "ThroneRoom", 
        "x": 0, 
        "y": 6, 
        "width": 6, 
        "height": 8
    } // ends definition starts room with ID 3
] // ends the list
```

 The area definition objects have the following properties :

| Property | Type | Description | Exemple values |
| - | - | - | - |
| `id` | _Number_ | A unique identifier (ID) for the area _in the map_. In the same map no areas should share the same ID, but you could have several areas from different map with the same ID. The ID must be greater that `0`.  | `1`, `4`, `10` |
| `mapId` | _Number_ | The identifier (ID) of the map in witch that area is defined. You can find the identifier on the top-left corner of the map properties in the editor (remove the leading 0s) | `1`, `9`, `14` |
| `name` | _String_ | The name of your area. It can be shared accross multiple areas from the same map. Having multiple areas with the same name allows the maker to create _meta areas_ with a complex shape. | `"ShootingRange"`, `"LivingRoom"` |
| `x` | _Number_ | The X coord of the top-left tile of the area. | `4`, `7` |
| `y` | _Number_ | The Y coord of the top-left tile of the area. | `3`, `11` |
| `width` | _Number_ | The width (in number of tiles) of the area. | `5`, `13` |
| `height` | _Number_ | The height (in number of tiles) of the area. | `2`, `6` |

 > _Naming the areas_
 >
 > Areas are simple rectangles, but in your games you may need areas with more
 > complex shapes, like an "U" shaped room or an "L" shaped corridor. 
 >
 > To achieve that you can define multiple areas (ie: one vertical and one
 > horizontal to make an "L") and give them the same name (ie: `"Corridor"`).
 >
 > The methods to retrieve areas from name or where the player is located will
 > always return a list of areas sharing the same name (even if the list
 > contains a single area). 

### Commands

There is no command for this plugin.

### Scripting

This plugin is designed for scripting other plugins. It provides some classes 
and extends the `Game_Map` prototype.

#### `Kuchulem.Areas.Area` class

This class reprsents an area as described in the data file.

##### Properties

| Property | Type | Description | Readonly |
| - | - | - | - |
| `id` | _Number_ | A unique identifier (ID) for the area _in the map_. In the same map no areas should share the same ID, but you could have several areas from different map with the same ID. The ID must be greater that `0`.  | ✔️ |
| `mapId` | _Number_ | The identifier (ID) of the map in witch that area is defined. You can find the identifier on the top-left corner of the map properties in the editor (remove the leading 0s) | ✔️ |
| `name` | _String_ | The name of your area. It can be shared accross multiple areas from the same map. Having multiple areas with the same name allows the maker to create _meta areas_ with a complex shape. | ✔️ |
| `x` | _Number_ | The X coord of the top-left tile of the area. | ✔️ |
| `y` | _Number_ | The Y coord of the top-left tile of the area. | ✔️ |
| `width` | _Number_ | The width (in number of tiles) of the area. | ✔️ |
| `height` | _Number_ | The height (in number of tiles) of the area. | ✔️ |

##### Methods

| Method | Return Type | Arguments | Description | Exemple |
| - | - | - | - | - |
| `isInside(x, y)` | _boolean_ | `x` (_Number_), `y` (_Number_) | Returns true if the coordinates (x, y) are inside the area. | `const isTileInside = area.isInside(3, 7);` |
| `isPlayerInside` | _boolean_ | - | Returns true if the player is inside the area | `const playerInside = area.isPlayerInside()` |

#### Game objects

This plugin does not add any game object.

> A game object in RMMZ is a constant variable that contains an object with
> properties and methods to be called in plugins or scripts.

##### $gameMap extensions

The Areas plugin adds some methods to the `Game_Map` prototype to retrieve the
areas.

> `$gameMap` is a game object from RPG Maker MZ core engine. It represents the
> actual map displayed in the game and is an instance of the `Game_Map` 
> prototype.

| Method | Return Type | Arguments | Description | Example |
| - | - | - | - | - |
| `area(areaId)` | _[Kuchulem.Areas.Area](#kuchulemareasarea-class)_ | `areaId` (_Number_) | Gets the area from the map that have the `areaId` ID. | `const area = $gameMap.area(4);` |
| `namedAreas(areaName)` | _[Kuchulem.Areas.Area](#kuchulemareasarea-class)[]_ | `areaName` (_String_) | Gets the areas from the map that share the name `areaName` | `const areas = $gameMap.namedAreas("WeaponsStorage");` |
| `playerAreas()` | _[Kuchulem.Areas.Area](#kuchulemareasarea-class)[]_ | - | Gets the area where the player is located and returns all areas that share the same name. | `const areas = $gameMap.playerAreas();` |
| `areas()` | _[Kuchulem.Areas.Area](#kuchulemareasarea-class)[]_ | - | Gets all the areas of the map | `const areas = $gameMap.areas();`

#### Examples

```js
// A method to check if the player is in the "Corridor" area :
function isPlayerInCorridor() {
    // We get all the areas with the name corridor
    const corridors = $gameMap.namedAreas("Corridor");
    // the corridors variable is an array of Kuchulem.Areas.Area

    // if no area named corridor treat the error as you wish
    if (corridors.length === 0) {
        // you can choose to return void or throw an error, or even return false
        throw new Error("No corridor area found");
    }

    // We filter the array of areas by keeping the one the player is inside
    // For that we use the "isPlayerInside" method of the area.
    const isInside = corridors.filter(area => area.isPlayerInside());

    // If an area matches the filter return true
    if (isInside.length > 0) {
        return true;
    } else { // if not area matches the filter, return false
        return false;
    }
}

// An alternative method to check if the player is in the "Corridor" area :
function isPlayerInCorridorAlt() {
    // Get the areas where there player is located
    const playerAreas = $gameMap.playerAreas();

    // Filter the areas that have the name "Corridor" (either all or none)
    return playerAreas.filter(area => area.name === "Corridor").length > 0;

    // An alternative is checking the name of the first area as they all will
    // share the same name
    return playerAreas.length > 0 && playerAreas[0].name === "Corridor";
}

```