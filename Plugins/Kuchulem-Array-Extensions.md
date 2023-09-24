
```
Plugin    Kuchulem_ArrayExtensions
Version   1.0.0
File      Kuchulem_ArrayExtensions.js
```

This plugin provides some extension methods for the `Array` prototype.

It extends the prototype to simplify some recuring operations on arrays like
checking if it contains any element or get a single element matching a
predicate.

This plugin is exclusively used for scripting and writing other plugins.

## Include

This plugins provides methods to be used in other plugins.

### Dependencies

This plugins requires the following plugins :
 - [Base](Kuchulem-Base)

### Add the plugin

1. Copy the `Kuchulem_ArrayExtensions.js` file in the `js/plugins` directory of your
   project.
2. In the RPG Maker MZ editor, open the plugin manager, double-clic on an 
   empty line and fetch the `Kuchulem_ArrayExtensions` plugins

### Plugin parameters

> A plugin parameter is an argument that can be set to a plugin in the plugin 
> manager of the editor. The parameters are set only once, when the plugin is 
> included, and can be used all along the execution of the game.

This plugin has no parameter

### Data file

This plugins does not use any data file.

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

Serveral mathods are added to the `Array` prototype.

> The `Array` prototype is a core functionnality of javascript.
>
> A large part of javascript developpers consider it a bad practice to extend
> the javascript prototypes.
> 
> My point on the subject is that extending is a core functionnality of
> prototypes that should be used.
>
> Howerver, has many functionnalities, it may lead to missunderstanding and
> unpredictable results if used without control. It is our responsibility as
> developers to make sure libraries (or in RMMZ plugins) do not interfer with
> our code base.
>
> So be warned that this plugin extends the core javascript prototype `Array`
> and you should check if in your code base or libs and plugins you add to your
> project there is no risk of overlapping.

#### Array extensions

The PluginName plugin adds some methods to the `Array` prototype to simplify
some recuring actions.

> `Array` is a javascript core prototype. It defines arrays of objects or 
> primitives and provides some methods to manipulate its content.

| Method | Return Type | Arguments | Description | Example |
| - | - | - | - | - |
| `any([predicate[, _thisArg]])` | _boolean_ | `predicate` (_Function_, optional), `_thisArg` (_any_, optional) | Checks if the array contains any element, returns true if there are elements. If `predicate` is defined it checks if any element of the array matches the predicate. If defined the `_thisArg` is used as the `this` statement of the predicate. If used without predicate, will return true if the array contains any element. | `[1, 4, 9].any(num => num <= 4); // returns true` |
| `first([predicate[, _thisArg]])` | _any_ | `predicate` (_Function_, optional), `_thisArg` (_any_, optional) | Returns the first element of the array, or null if array is empty. If `predicate` is defined it returns the first element of the array that matches the predicate, or null if no element matches. If defined the `_thisArg` is used as the `this` statement of the predicate. | `[1, 4, 9].first(num => num <= 4); // returns 1` |
| `last([predicate[, _thisArg]])` | _any_ | `last` (_Function_, optional), `_thisArg` (_any_, optional) | Returns the last element of the array, or null if array is empty. If `predicate` is defined it returns the last element of the array that matches the predicate, or null if no element matches. If defined the `_thisArg` is used as the `this` statement of the predicate. | `[1, 4, 9].last(num => num <= 4); // returns 4` |

#### Examples

```js
const npcs = [
    {
        "name": "John Doe",
        "class": 1,
        "Sprite": {
            "name": "Actors1",
            "index": 4
        }
    },
    {
        "name": "Jeanne D'arc",
        "class": 3,
        "Sprite": {
            "name": "Actors2",
            "index": 3
        }
    },
    {
        "name": "Richard Lionheart",
        "class": 1,
        "Sprite": {
            "name": "Actors3",
            "index": 2
        }
    },
    {
        "name": "Robin Of Locksley",
        "class": 2,
        "Sprite": {
            "name": "Actors2",
            "index": 1
        }
    }
]

const vilains = [];

// Check if there is any entry in "npcs" array
const anyNpc = npcs.any(); // anyNpcs = true
// Check if there is any entry in "vilains" array
const anyVilain = vilains.any(); // anyVilain = false

// Check if there is any entry with property "class" = 1 in "npcs array
const anyClass1 = npcs.any(npc => npc.class === 1); // anyClass1 = true

// Get the first entry of npcs array
const first = npcs.first();

// Get the first entry with property "sprite.name" = "Actors2"
const firstActors2 = npcs.first(npc => npc.sprite.name === "Actors2");
// firstActors2 = object "Jeanne D'arc"

// Get the last entry of npcs array
const last = npcs.last();

// Get the first entry with property "sprite.name" = "Actors2"
const lastClass1 = npcs.last(npc => npc.class === 1);
// lastClass1 = object "Richard Lionheart"
```