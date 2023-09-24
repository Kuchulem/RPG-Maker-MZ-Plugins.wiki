
```
Plugin    Kuchulem_Base
Version   1.0.0
File      Kuchulem_Base.js
```

This plugins is required by all other plugins of this repository.

It provides static methods to register data files and game objects in the RPG
Maker MZ engine. 

It is used exclusively for plugins scripting

## Include

This plugins provides methods to be used in other plugins.

### Dependencies

This plugin as no dependancies

### Add the plugin

1. Copy the `Kuchulem_Base.js` file in the `js/plugins` directory of your
   project.
2. In the RPG Maker MZ editor, open the plugin manager, double-clic on an 
   empty line and fetch the `Kuchulem_Base` plugins

### Plugin parameters

> A plugin parameter is an argument that can be set to a plugin in the plugin 
> manager of the editor. The parameters are set only once, when the plugin is 
> included, and can be used all along the execution of the game.

This plugin has no parameter.

### Data file

This plugin uses no data file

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

This plugin is used for scripting other plugins. It provides methods to include
data objects and game objects.

#### Kuchulem Static object

The static object `Kuchulem` provides static methods. 

##### Static Methods

| Method | Return Type | Arguments | Description | Exemple |
| - | - | - | - | - |
| `Kuchulem.registerDatabaseFile(name, src)` | _void_ | `name` (_string_), `src` (_string_) | Registers a new data file. `name` will be the constant where the data will be stored (ie: `$dataMaps`) and `src` the JSON source file name | `Kuchulem.registerDatabaseFile("$dataAreas", "Areas.json");` |
| `Kuchulem.createGameObject(name, obj[, addToSaves])` | _void_ | `name` (_string_), `obj` (_any_), `addToSaves` (_boolean_, optional) | Creates a gale object from the `obj` object and stores it in a global varialbe named with `name`. The third optional parameter will include the game object in the save mechanics of the game (default to `false`) | `Kuchulem.createGameObject("$gameJournal", new Journal(), true);` |

#### Game objects

This plugin does not provide any game object

> A game object in RMMZ is a constant variable that contains an object with
> properties and methods to be called in plugins or scripts.

#### Examples

```js
// register a data file

/**
 * Npcs.json :
 * ------------------------------------
 * [
 *     {
 *         "name": "John Doe",
 *         "class": 1,
 *         "Sprite": {
 *             "name": "Actors1",
 *             "index": 4
 *         }
 *     },
 *     {
 *         "name": "Jeanne Darc",
 *         "class": 3,
 *         "Sprite": {
 *             "name": "Actors2",
 *             "index": 3
 *         }
 *     }
 * ]
 * ------------------------------------
 */

/**
 * Npc class
 */
function Npc() {
    this.initialize(...arguments);
};

/**
 * Initialize the NPC with parameters
 */
Npc.prototype.initialize = function(name, class, sprite) {
    this.name = name;
    this.class = class;
    this.sprite = sprite;
};

/**
 * Static method to load a NPC by its id from the NPCs data file
 */
Npc.load = function (id) {
    const npcFromData = $dataNpcs.filter(npc => npc.id === id);

    if (npcFromData.length > 0) {
        const npc = npcFromData[0];
        return new Npc(npc.name, npc.class, npc.sprite);
    } else {
        throw new Error(`NPC with ID ${id} not found`)
    }
};

Kuchulem.registerDatabaseFile("$dataNpcs", "Npcs.json");
// The $dataNpcs global variable will then be available like used in the
// Npc.load method above.

/**
 * NPCs Manager class
 */
function NpcManager() {
    this.initialize(...arguments);
}

NpcManager.prototype.initialize = function() {
    this._npcs = [];
};

NpcManager.prototype.loadNpcs = function() {
    $dataNpcs.forEach(npc => {
        this._npcs.push(new Npc(npc.name, npc.class, npc.sprite));
    });
};

Kuchulem.createGameObject("$gameNpcs", new NpcManager(), true);
// This will create a global variable name $gameNpcs witch will be saved with
// other core game objects when the player saves the game.

/**
 * Some game object prototype
 */
function MyGameObjectProto() {
    // some code
}

// some prototype definition for MyGameObjectProto

Kuchulem.createGameObject("$gameNpcs", new MyGameObjectProto());
// The thirst param is not set, it is equivalent to false. The game object will
// not be saved with the game.

```