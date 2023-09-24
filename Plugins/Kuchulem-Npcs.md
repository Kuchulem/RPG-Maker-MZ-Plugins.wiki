
```
Plugin    Kuchulem_Npcs
Version   1.0.0
File      Kuchulem_Npcs.js
```

This plugin allows makers to create NPCs (Non-Playable Characters) in their
game to have them eventually evolve during the player's jorney.

Those NPCs are defined in a data file and their evolution is saved thanks to a
game object.

It relies on a database JSON file to be included in the `data` folder of your game.

NPCs have several properties like name, appearence, etc. In a game map NPCs can be
attached to an event to be displayed and manage their behaviour throught the game
events.

## Include

This plugins provides commands and methods to be used both in the editor or in other plugins.

### Dependencies

This plugins requires the following plugins :
- [Base](Kuchulem-Base)
- [Array Extensions](Kuchulem-Array-Extensions)

### Add the plugin

1. Copy the `Kuchulem_Npcs.js` file in the `js/plugins` directory of your
   project.
2. Create a `Npcs.json` file, more information [here](#data-file)
3. In the RPG Maker MZ editor, open the plugin manager, double-clic on an 
   empty line and fetch the `Kuchulem_Npcs` plugins

### Plugin parameters

> A plugin parameter is an argument that can be set to a plugin in the plugin 
> manager of the editor. The parameters are set only once, when the plugin is 
> included, and can be used all along the execution of the game.

This plugin has a single parameter :

| Parameters | Type | Description | Example |
| - | - | - | - |
| `Data file` | _string_ | The name of the data fie that holds the areas definition | `"Npcs.json"` |

### Data file

This plugin relies on a data file `Npcs.json`. You will have to 
create it and add it to the `data` directory of your project (where are located
the RMMZ JSON data files).

> You can change the name of the data file with the plugin parameter `Data file (Npcs)`. For convenience this documentation uses the `Npcs.json` name.

> If you are not familiar to JSON structure let's have a look to
> [JSON data structure](../Miscellaneous/JSON-data-structure)


That data file contains a list (array) of objects representing a room 
definition.

```js
[ // starts the list
    {  // starts definition of NPC with ID 1
        "id": 1,
        "firstName": "Alice",
        "lastName": "Liddell",
        "characterName": "Npc_Sprites_01",
        "characterIndex": 1,
        "faceName": "NPC_faces_01",
        "faceIndex": 1,
        "caracteristics": { // characteristics can be anything you wish, this is only an example
            "strenght": 10,
            "dexterity": 14,
            "constitution": 9,
            "charisma": 16,
            "intelligence": 16,
            "wisdom": 12
        }
    }, // ends definition of NPC with ID 1
    // other NPC goes there
] // ends the list
```

 The NPC definition objects have the following properties :

| Property | Type | Description | Exemple values |
| - | - | - | - |
| `id` | _Number_ | A unique identifier (ID) for the NPC. The ID must be greater that `0`.  | `1`, `4`, `10` |
| `firstName` | _String_ | The first name of your NPC.  | `"Luke"` |
| `lastName` | _String_ | The last name of your NPC.  | `"Skywalker"` |
| `characterName` | _String_ | The name of the sprite to use to define the appearance of your NPC in the map.  | `"Actors01"` |
| `characterIndex` | _String_ | The index in the sprite to use to define the appearance of your NPC in the map.  | `1` |
| `faceName` | _String_ | The name of the sprite to use to define the face of your NPC (ie: for conversations).  | `"Faces01"` |
| `faceIndex` | _String_ | The index in the sprite to use to define the face of your NPC (ie: for conversations).  | `1` |
| `caracteristics` | _Object_ | An object with properties of your choice to define your NPC. This will be used only by your own code. | `{ "forceAffinity": 80, ... }` |

## Usage

This plugin is used to define NPCs and attach game events to them. The data
file provides the definition and the [Define NPC (defineNpc)](#commands) 
command associates the NPC to an event.

An event associated to an NPC see its appearance on the map fits the NPC for
all of its pages, __exept__ for the first one.

The first page should be considered as if the NPC was not present on the map. 
The other pages `Image` property will be replaced by the one corresponding to
the NPC's appearence. Every other behaviours of the event will remain as 
configured in the editor.

Other plugins can rely on this NPC/event association to adapt the behaviour of
their commands.

### Editor

#### Commands

| Command | Arguments | Description |
| - | - | - |
| `Define NPC (defineNpc)` | `NPC ID (npcId)` (_Number_) | Associates an NPC to the current event |
| `Define Npc Event (defineNpcEvent)` | `NPC ID (npcId)` (_Number_), `Event ID (eventId)` (_Number_) | Associates an NPC the event with ID `Event ID (eventId)` |
| `Undefine NPC (undefineNpc)` | - | Dissociates the NPC from the current event |
| `Undefine Npc Event (undefineNpcEvent)` | `Event ID (eventId)` (_Number_) | Dissociates the NPC from the event with ID `Event ID (eventId)` |
| `Change NPC appearence (changeNpcAppearence)` | `NPC ID (npcId)` (_Number_), `Character sprite name (characterName)` (_String_), `Character Index (characterIndex)` (_Number_), `Face sprite name (faceName)` (_String_), `Face Index (faceIndex)` (_Number_) | Changes the NPC with ID `NPC ID (npcId)` apearence. |

#### Control caracters and strings

Control caracters and control strings are added in messages to be replaced by
a value provided by the plugin.

> With the [Kuchulem_Messages](Kuchulem-messages) plugin it is possible to 
> register custom caracters or strings for plugins.

| Control | Parameter | Description | Example |
| - | - | - | - |
| `\Npc{info}[id]` | `info` : the NPC info to get, `id` : the id of the NPC | Displays an info about the NPC. the `info` parameter can be : first name : `firstName`, last name : `lastName` or full name : `fullName`. To get the info in upper case write the `info` parameter in upper case ie: `FIRSTNAME`. | `Hello, I'm \Npc{fullName}[1], a visitor in wonderland.` displays `Hello, I'm Alice Liddell, a visitor in wonderland.` |

### Scripting

By default this plugin only provides an image change for events according to 
NPCs they are associated to.

But this means that if you change an NPC's appearance (`characterName` and/or
`characterIndex`) the associated events will change too.

It is possible for other plugins to access this association to retrieve the NPC
from the event.

#### `Kuchulem.Npcs.Npc` prototype

This prototype represents an NPC.

##### Properties

| Property | Type | Description | Readonly |
| - | - | - | - |
| `id` | _Number_ | A unique identifier (ID) for the NPC.  | ✔️ |
| `firstName` | _String_ | The first name of the NPC.  | - |
| `lastName` | _String_ | The last name of the NPC.  | - |
| `characterName` | _String_ | The name of the sprite used to define the appearance of the NPC in the map.  | - |
| `characterIndex` | _String_ | The index in the sprite used to define the appearance of the NPC in the map.  | - |
| `faceName` | _String_ | The name of the sprite used to define the face of the NPC (ie: for conversations).  | - |
| `faceIndex` | _String_ | The index in the sprite used to define the face of the NPC (ie: for conversations).  | - |
| `caracteristics` | _Object_ | An object with properties to define the NPC. | ✔️ |

##### Methods

There is no method for this prototype.

#### Game objects

This plugin provides the `$gameNpcs` game object witch allows to get a 
[Kuchulem.Npcs.Npc](#kuchulemnpcsnpc-prototype) instance.

> A game object in RMMZ is a constant variable that contains an object with
> properties and methods to be called in plugins or scripts.

| Method | Return Type | Arguments | Description | Example |
| - | - | - | - | - |
| `npc(npcId)` | _[Kuchulem.Npcs.Npc](#kuchulemnpcsnpc-prototype)_ | `npcId` (_Number_) | Gets the npc that have the `npcId` ID. | `const npc = $gameNpcs.npc(4);` |

##### Game_Event extensions

The KuchulemNpcs plugin adds one methods to the `Game_Event` prototype to 
retrieve the associated NPCs.

> `$gameObject` is a game object from RPG Maker MZ core engine. It represents...

| Method | Return Type | Arguments | Description | Example |
| - | - | - | - | - |
| `npc()` | _[Kuchulem.Npcs.Npc](#kuchulemnpcsnpc-prototype)_ | - | Gets the npc that is assiciated to the event. If no NPC is associated, returns null. | `const npc = event.npc();` |

#### Examples

Retrieving an NPC from the `$gameNpcs` game object 

```js

const npc = $gameNpcs.npc(2);
// npc contains the instance of Kuchulem.Npcs.Npc with ID 2

```

Retrieving the NPC from the event in a plugin command.

```js

// Plugin
(() => {
   /**
    * Method that is called by "myPluginCommandName" command
    * Using a named function (or any static or prototype method) will ensure
    * that the Game_Interpreter is binded to the function/method (that means
    * the "this" statement of the funciton will refer to the instance of
    * Game_Interpreter that called the method)
    * 
    * The Game_Interpreter prototype contains context abour the command call
    * as the id of the event that calls the method.
    */
   const myPluginCommand = function(args) {
      const gameInterpreter = this; // the function is binded to the game 
                                    // interpreter
      // The game interpreter has a eventId() method to get the event that 
      // called the command
      const event = $gameMap.event(gameInterpreter.eventId());

      const npc = event.npc();
      if (npc) { // if an NPC is associated to the event
         // do your magic !
      } else {
         // do your worse !
      }
   }

   // We register the command
   PluginManager.registerCommand("MyPluginName", "myPluginCommandName", myPluginCommand);
})();

```