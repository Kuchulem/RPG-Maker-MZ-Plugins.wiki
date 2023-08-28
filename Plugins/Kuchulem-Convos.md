
```
Plugin    Kuchulem_Convos
Version   1.0.0
File      Kuchulem_Convos.js
```

This plugin provides commands to set or unset an event's attached NPC as 
default speacker in messages.

When the event's NPC is set as speaker all following messages will display his
face and name instead of the one configured in editor.

## Include

This plugins provides commands to be used in the editor.

### Dependencies

This plugins requires the following plugins :
 - [Base](Kuchulem-Base)
 - [Array extensions](Kuchulem-Array-Extensions)
 - [NPCs](Kuchulem-Npcs)

### Add the plugin

1. Copy the `Kuchulem_Convos.js` file in the `js/plugins` directory of your
   project.
3. In the RPG Maker MZ editor, open the plugin manager, double-clic on an 
   empty line and fetch the `Kuchulem_Convos` plugins

### Plugin parameters

> A plugin parameter is an argument that can be set to a plugin in the plugin 
> manager of the editor. The parameters are set only once, when the plugin is 
> included, and can be used all along the execution of the game.

This plugin has no parameter :

### Data file

This plugin doesn't rely on any data file.

## Usage

In an event that is attached to an NPC (see [NPCs plugin](Kuchulem-Npcs)) use
one of the two methods this plugin provides to set or unset the event's NPC as 
default speaker.

### Commands

| Command | Arguments | Description |
| - | - | - |
| `Set NPC as speaker` | - | For all the following messages set in the current event the event's associated NPC's face and name will be used instead of those configured in the message. |
| `Reset the speaker` | - | Undoes the `Set NPC as speaker` command. All following messages will display as they are initialy configure. |

### Scripting

This plugin does not provide any scripting utilities appart from the 
`Game_Event` class that is overloaded with three methods.

#### `Game_Event` Methods

| Method | Return Type | Arguments | Description | Exemple |
| - | - | - | - | - |
| `isNpcSpeaker()` | _boolean_ | - | Returns true if the NPC is the speaker (`Set NPC as speaker` has bee called). | `const isSpeaker = event.isNpcSpeaker()` |
| `setNpcSpeaker()` | _void_ | - | Sets the NPC as speaker. | `event.setNpcSpeaker()` |
| `resetNpcSpeaker()` | _void_ | - | Unsets the NPC as speaker. | `event.resetNpcSpeaker()` |

#### Examples

```js
// Plugin
(() => {

   function isEventNpcSpeaker(eventId) {
      const event = $gameMap.event(eventId);
      return event.isNpcSpeaker();
   }

   function setEventNpcSpeaker(eventId) {
      const event = $gameMap.event(eventId);
      event.setNpcSpeaker();
   }

   function resetEventNpcSpeaker(eventId) {
      const event = $gameMap.event(eventId);
      event.resetNpcSpeaker();
   }
});

```