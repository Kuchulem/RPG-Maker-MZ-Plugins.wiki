
```
Plugin    Kuchulem_Messages
Version   1.0.0
File      Kuchulem_Messages.js
```

This plugin allows makers to add control strings to messages from their 
plugins.

The messages displayed in RPG Maker MZ uses control caracters that are
replaced by various values when the game is running like `\V[1]` that is replaced by the value of the variable with ID `1`.

Control strings work the same way, each plugin can define and register 
control strings that will be replaced by any string needed.

For example the [Kuchulem_Npcs](Kuchulem-Npcs) plugin adds the control string
`\Npc{firstName}[n]` to display the firstname of the NPC with ID `1`.

Any string returned by the parsers can contain control caracters or strings as
they will be parsed again.


## Include

This plugins provides prototypes that can be instanciated or extended 
and a gameobject that provides a method to register parsers.

Those are used exclusively in scripting.

### Dependencies

This plugins requires the following plugins :
 - [Base](Kuchulem-Base)
 - [Array extensions](Kuchulem-Array-Extensions)

### Add the plugin

1. Copy the `Kuchulem_Messages.js` file in the `js/plugins` directory of your
   project.
2. In the RPG Maker MZ editor, open the plugin manager, double-clic on an 
   empty line and select the `Kuchulem_Messages` plugins.

### Plugin parameters

> A plugin parameter is an argument that can be set to a plugin in the plugin 
> manager of the editor. The parameters are set only once, when the plugin is 
> included, and can be used all along the execution of the game.

This plugin has a no parameter.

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

#### `Kuchulem_Messages_Parser_Match` prototype

This prototype defines a match from a parser.

It must be returned by the `matches(controlString)` method of a
[Kuchulem_Messages_Parser_Base](#kuchulem_messages_parser_base-abstract-prototype)
implementation.

##### Constructor arguments

The contructor take two arguments :

| Argument | Type | Description |
| - | - | - |
| `parser` | _[Kuchulem_Messages_Parser_Base](#kuchulem_messages_parser_base-abstract-prototype)_ | the parser that matched |
| `parameter` | _any_ | the paramter provided by the control string, if it expects any. |

##### Properties

Their are no public properties for this prototype.

##### Methods

| Method | Return Type | Arguments | Description | Exemple |
| - | - | - | - | - |
| `parser()` | _[Kuchulem_Messages_Parser_Base](#kuchulem_messages_parser_base-abstract-prototype)_ | - | Returns the parser that matched the control string | `const parser = match.parser();` |
| `parameter()` | _any_ | - | Returns the parameter that the parser extracted from the control string if it expected any. | `const parameter = match.parameter();` |

#### `Kuchulem_Messages_Parser_Base` abstract prototype

This abstract prototype must be the base of prototypes that defines control 
strings and their replacement in messages.

> Abstract prototypes do not really exist in javascript. But that prototype is
> meant to be extended and defines methods to be overloaded.
>
> If the contructor or the methods are not overloaded they will throw errors.

##### Properties

Their are no public properties for this prototype.

##### Methods

| Method | Return Type | Arguments | Description | Exemple |
| - | - | - | - | - |
| `matches(controlQString)` | _[Kuchulem_Messages_Parser_Match](#kuchulem_messages_parser_match-prototype)_ | `controlString` (_string_) | Returns an instance of [Kuchulem_Messages_Parser_Match](#kuchulem_messages_parser_match-prototype) that contains the matching parser and the parameter that the control string may contain. | `const match = parser.match("Npc{firstName}[1]");` |
| `callback()` | _Function_ | - | Returns the callback to be executed to get the replacement value for the control string. The callback will receive up to two arguments : the [Kuchulem_Messages_Interpreter](#kuchulem_messages_interpreter-prototype) and the parameter from the control string (if any). |
| `thisArg()` | _any_ | - | Returns the object to be used for the `this` statement in the `callback()` of the parser. If `null` or `undefined` is returned, the `this` statement will refere to the [Kuchulem_Messages_Interpreter](#kuchulem_messages_interpreter-prototype). |

#### `Kuchulem_Messages_Parser` prototype

This prototype defines a simple parser that can be used to add a simple control
string to the game.

It extends the [Kuchulem_Messages_Parser_Base](#kuchulem_messages_parser_base-abstract-prototype) abstract prototype.

##### Constructor arguments

The contructor take four arguments :

controlCaracter, hasParameter, callback, thisArg

| Argument | Type | Description | Example |
| - | - | - | - |
| `controlCaracter` | _string_ | the caracter or string to search for | `"Time"`
| `hasParameter` | _boolean_ | Weither the control string expects a parameter. | `false` |
| `callback` | _Function_ | The callback to run when the control string is found. The callback will receive up to two arguments : the [Kuchulem_Messages_Interpreter](#kuchulem_messages_interpreter-prototype) and the parameter from the control string (if any). |
| `thisArg` | _any_ | The object to be used for the `this` statement in the `callback()` of the parser. If `null` or `undefined`, the `this` statement will refere to the [Kuchulem_Messages_Interpreter](#kuchulem_messages_interpreter-prototype). |

##### Properties

Their are no public properties for this prototype.

##### Methods

see [Kuchulem_Messages_Parser_Base methods](#methods-1).

#### `Kuchulem_Messages_Interpreter` prototype

This prototype will hold all the mechanics to apply the registered parsers to a
message and execute the right callback to replace the control string by a
value.

#### Game objects

This plugin adds the `$messageParsers` game object that is used to register
parsers created in plugins. 

> A game object in RMMZ is a constant variable that contains an object with
> properties and methods to be called in plugins or scripts.

##### Methods

| Method | Return Type | Arguments | Description | Exemple |
| - | - | - | - | - |
| `registerParser(parser)` | _void_ | `parser` (_[Kuchulem_Messages_Parser_Base](#kuchulem_messages_parser_base-abstract-prototype)_) | Adds an instance of [Kuchulem_Messages_Parser_Base](#kuchulem_messages_parser_base-abstract-prototype) to the list of parsers to be executed on messages. | `$gameMessages.registerParser(customParser);` |
| `parsers()` | _[Kuchulem_Messages_Parser_Base](#kuchulem_messages_parser_base-abstract-prototype)[]_ | - | Returns the list of parsers that are already registered | `const parsers = $gameMessages.parsers();`

#### Examples

Defining simple parsers using [Kuchulem_Messages_Parser](#kuchulem_messages_parser-prototype) prototype:

```js
// Plugin definition
(() => {
   // Defines a parser with no param that returns the current real life time
   const realLifeTimeParser = new Kuchulem_Messages_Parser(
        "RLTime", 
        false, 
        () => (new Date()).toUTCString();
    );
   // Will replace \RLTime in messages by something like "Sun, 24 Sep 2023 06:00:19 GMT"

   // Defines a parser with a parameter that will fetch the name of an item.
   const itemNameParser = new Kuchulem_Messages_Parser(
        "Item", 
        false, 
        (messagesInterpreter, itemId) => {
            const id = Number(itemId); // the parameter is always a string
            const item = $dataItems[id];
            if (!!item) {
               return item.name;
            }

            return "no item found";
        }
   );
   // Will replace \Item[n] in messages by the name of the item with ID n.

   // register the parsers
   $messageParsers.registerParser(realLifeTimeParser);
   $messageParsers.registerParser(itemNameParser);
})();

```

Defining a more complex parser extending the 
[Kuchulem_Messages_Parser_Base](#kuchulem_messages_parser_base-abstract-prototype) 
abstract prototype (example from [Kuchulem_Npcs](Kuchulem-Npcs)) plugin:

```js

// Plugin definition
(() => {
   // Create a parser prototype to find Npcs properties.
   // The control string will be like : \Npcs{property}[id] where property can
   // be a string in the list:
   // - firstName (the first name of the Npc)
   // - lastName (the last name of the Npc)
   // - fullName (the full name - first and last names - of the Npc)
   // - FIRSTNAME (the first name in uppercase of the Npc)
   // - LASTNAME (the last name in uppercase of the Npc)
   // - FULLNAME (the full name in uppercase of the Npc)

   // Constructor of the prototype
   function Kuchulem_Npc_MessageParser() {
      this._regExp = /Npc\{(\w+)\}\[(\d+)\]/;
   }

   // Extending Kuchulem_Messages_Parser_Base abstract prototype
   Kuchulem_Npc_MessageParser.prototype = Object.create(Kuchulem_Messages_Parser_Base.prototype);
   Kuchulem_Npc_MessageParser.prototype.constructor = Kuchulem_Npc_MessageParser;

   // Overloading the abstract method "matches(controlString)" In this case, 
   // the control string is tested against a regular expression.
   Kuchulem_Npc_MessageParser.prototype.matches = function(controlString) {
      if (!this._regExp.test(controlString)) {
         return null;
      }

      const matches = this._regExp.exec(controlString);

      // Returns the Kuchulem_Messages_Parser_Match instance. the parameter
      // argument is used to store an object containing both the npc property
      // and the npc ID to use to get the right value. 
      return new Kuchulem_Messages_Parser_Match(this, { info: matches[1], npcId: Number(matches[2])});
   }

   // Overloading the abstract method "callback()" to return a function that
   // interprets the match object to return the right value. 
   Kuchulem_Npc_MessageParser.prototype.callback = function() {
      return function(interpreter, parameter) {
         const npc = $gameNpcs.npc(parameter.npcId);
         switch(parameter.info) {
               case "firstName":
                  return npc.firstName;
               case "lastName":
                  return npc.lastName;
               case "fullName":
                  // the full name is a composition of first and last names so
                  // we return a string that will be parsed to get each in the
                  // expected order.
                  return `\\Npc{firstName}[${npc.id}] \\Npc{lastName}[${npc.id}]`
               case "FIRSTNAME":
                  return npc.firstName.toLocaleUpperCase();
               case "LASTNAME":
                  return npc.lastName.toLocaleUpperCase();
               case "FULLNAME":
                  // the full name is a composition of first and last names in
                  // uppercase, so we return a string that will be parsed to
                  // get each in the expected order.
                  return `\\Npc{FIRSTNAME}[${npc.id}] \\Npc{LASTNAME}[${npc.id}]`
         }
      };
   }

   // Register an instance of the parser
   $messageParsers.registerParser(new Kuchulem_Npc_MessageParser());
})();
```