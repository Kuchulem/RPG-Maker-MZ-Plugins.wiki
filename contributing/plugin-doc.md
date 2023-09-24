
```
Plugin    Plugin_Name
Version   1.0.0
File      Plugin_Name.js
```

[Description]

It relies on a database JSON file to be included in the `data` folder of your game.

[Info about the mechanics]

[Usages]

## Include

This plugins provides commands and methods to be used both in the editor or in other plugins.

### Dependencies

This plugins requires the following plugins :
 - [Base](Kuchulem-Base)
 - [Array extensions](Kuchulem-Array-Extensions)

### Add the plugin

1. Copy the `Plugin_Name.js` file in the `js/plugins` directory of your
   project.
2. Create a `DataFile.json` file, more information [here](#data-file)
3. In the RPG Maker MZ editor, open the plugin manager, double-clic on an 
   empty line and fetch the `Plugin_Name` plugins

### Plugin parameters

> A plugin parameter is an argument that can be set to a plugin in the plugin 
> manager of the editor. The parameters are set only once, when the plugin is 
> included, and can be used all along the execution of the game.

This plugin has a single parameter :

| Parameters | Type | Description | Example |
| - | - | - | - |
| `Data file` | _string_ | The name of the data fie that holds the areas definition | `"DataFile.json"` |

### Data file

This plugin relies on a data file `DataFile.json`. You will have to 
create it and add it to the `data` directory of your project (where are located the RMMZ JSON data files).

> You can change the name of the data file with the plugin parameter `Data file (dataFile)`. For convenience this documentation uses the `DataFile.json` name.

> If you are not familiar to JSON structure let's have a look to
> [JSON data structure](../Miscellaneous/JSON-data-structure)


That data file contains a list (array) of objects representing a room 
definition.

```js
[ // starts the list
    {  // starts definition of DATA with ID 1
    }, // ends definition of DATA with ID 1
    // other DATA goes there
] // ends the list
```

 The DATA definition objects have the following properties :

| Property | Type | Description | Exemple values |
| - | - | - | - |
| `id` | _Number_ | A unique identifier (ID) for the area _in the map_. In the same map no areas should share the same ID, but you could have several areas from different map with the same ID. The ID must be greater that `0`.  | `1`, `4`, `10` |

## Usage

### Editor

#### Commands

| Command | Arguments | Description |
| - | - | - |

#### Control caracters and strings

Control caracters and control strings are added in messages to be replaced by
a value provided by the plugin.

> With the [Kuchulem_Messages](Kuchulem-messages) plugin it is possible to 
> register custom caracters or strings for plugins.

| Control | Parameter | Description | Example |
| - | - | - | - |

### Scripting


#### `Kuchulem.PluginName.Class` prototype

This prototype reprsents ...

##### Properties

| Property | Type | Description | Readonly |
| - | - | - | - |
| `id` | _Number_ | A unique identifier (ID) for the area _in the map_. In the same map no areas should share the same ID, but you could have several areas from different map with the same ID. The ID must be greater that `0`.  | ✔️ |

##### Methods

| Method | Return Type | Arguments | Description | Exemple |
| - | - | - | - | - |
| `isInside(x, y)` | _boolean_ | `x` (_Number_), `y` (_Number_) | Returns true if the coordinates (x, y) are inside the area. | `const isTileInside = area.isInside(3, 7);` |

#### Kuchulem.PluginName Static object

The static object `Kuchulem.PluginName` provides static properties and methods. 

##### Static properties

| Property | Type | Description | Readonly |
| - | - | - | - |
| `Kuchulem.PluginName.id` | _Number_ | A unique identifier (ID) for the area _in the map_. In the same map no areas should share the same ID, but you could have several areas from different map with the same ID. The ID must be greater that `0`.  | ✔️ |

##### Static Methods

| Method | Return Type | Arguments | Description | Exemple |
| - | - | - | - | - |
| `Kuchulem.PluginName.isInside(x, y)` | _boolean_ | `x` (_Number_), `y` (_Number_) | Returns true if the coordinates (x, y) are inside the area. | `const isTileInside = area.isInside(3, 7);` |

#### Game objects

This plugin ...

> A game object in RMMZ is a constant variable that contains an object with
> properties and methods to be called in plugins or scripts.

##### $gameObject extensions

The PluginName plugin adds some methods to the `Game_Proto` prototype to 
retrieve the areas.

> `$gameObject` is a game object from RPG Maker MZ core engine. It represents...

| Method | Return Type | Arguments | Description | Example |
| - | - | - | - | - |
| `area(areaId)` | _[Kuchulem_Areas_Area](#kuchulemareasarea-class)_ | `areaId` (_Number_) | Gets the area from the map that have the `areaId` ID. | `const area = $gameMap.area(4);` |

#### Examples

```js

```