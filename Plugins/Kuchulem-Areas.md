
```
Plugin    Kuchulem_Areas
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

## Include

This plugins provides commands and methods to be used both in the editor or in other plugins.

### Dependencies

This plugins requires the following plugins :
 - [Base](Kuchulem-Base)
 - [Array extensions](Kuchulem-Array-Extensions)

### Add the plugin

1. Copy the `Kuchulem_Areas.js` file in the `js/plugins` directory of your
   project.
2. Create a `Areas.json` file, more information [here](#data-file)
3. In the RPG Maker MZ editor, open the plugin manager, double-clic on an 
   empty line and fetch the `Kuchulem_Areas` plugins

### Plugin parameters

> A plugin parameter is an argument that can be set to a plugin in the plugin manager of the editor. The parameters are set only once, when the plugin is included, and can be used all along the execution of the game.

This plugin has a single parameter :

| Paramters | Type | Description | Example |
| - | - | - | - |
| `Data file` | _string_ | The name of the data fie that holds the areas definition | `"Areas.json"` |

### Data file

This plugin relies on a data file `Areas.json`. You will have to 
create it and add it to the `data` directory of your project (where are located the RMMZ JSON data files).

> You can change the name of the data file with the plugin parameter `Data file (dataFile)`. For convenience this documentation uses the `Areas.json` name.

> If you are not familiar to JSON structure let's have a look to
> [JSON data structure](../Miscellaneous/JSON-data-structure)


That data file contains a list (array) of objects representing a room 
definition.

```js
[ // starts the list
    {  // starts definition of area with ID 1
        "id": 1, 
        "mapId": 9, 
        "name": "Corridor", 
        "x": 0, 
        "y": 0, 
        "width": 15, 
        "height": 6
    }, // ends definition of area with ID 1
    // other areas goes there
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

## Usage

### Editor

#### Commands

There is no command for this plugin.

#### Control caracters and strings

Control caracters and control strings are added in messages to be replaced by
a value provided by the plugin.

> With the [Kuchulem_Messages](Kuchulem-messages) plugin it is possible to 
> register custom caracters or strings for plugins.

There is no control carater nor string for this plugin

### Scripting

This plugin is designed for scripting other plugins. It provides some classes 
and extends the `Game_Map` prototype.

#### `Kuchulem_Areas_Area` class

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
| `area(areaId)` | _[Kuchulem_Areas_Area](#kuchulemareasarea-class)_ | `areaId` (_Number_) | Gets the area from the map that have the `areaId` ID. | `const area = $gameMap.area(4);` |
| `namedAreas(areaName)` | _[Kuchulem_Areas_Area](#kuchulemareasarea-class)[]_ | `areaName` (_String_) | Gets the areas from the map that share the name `areaName` | `const areas = $gameMap.namedAreas("WeaponsStorage");` |
| `playerAreas()` | _[Kuchulem_Areas_Area](#kuchulemareasarea-class)[]_ | - | Gets the area where the player is located and returns all areas that share the same name. | `const areas = $gameMap.playerAreas();` |
| `areas()` | _[Kuchulem_Areas_Area](#kuchulemareasarea-class)[]_ | - | Gets all the areas of the map | `const areas = $gameMap.areas();`

#### Examples

```js
// A method to check if the player is in the "Corridor" area :
function isPlayerInCorridor() {
    // We get all the areas with the name corridor
    const corridors = $gameMap.namedAreas("Corridor");
    // the corridors variable is an array of Kuchulem_Areas_Area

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