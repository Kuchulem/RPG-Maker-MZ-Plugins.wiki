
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

This plugin has no parameter.

### Data file

This plugin doesn't rely on any data file.

## Usage

In an event that is attached to an NPC (see [NPCs plugin](Kuchulem-Npcs)) use
one of the two methods this plugin provides to set or unset the event's NPC as 
default speaker.

### Editor

#### Commands

| Command | Arguments | Description |
| - | - | - |
| `Set attached NPC as speaker` | - | For all the following messages set in the current event the event's associated NPC's face and name will be used instead of those configured in the message. |
| `Set an NPC as speaker` | `NPC ID (npcId)` _number_ | For all the following messages set in the current event, the NPC with `npcId` ID face and name will be used instead of those configured in the message. |
| `Set actor as speaker` | `Actor (actorId)` _actor (number)_ | For all the following messages set in the current event, the actor with `actorId` ID face and name will be used instead of those configured in the message. |
| `Reset the speaker` | - | Undoes the `Set NPC as speaker` command. All following messages will display as they are initialy configure. |

#### Control caracters and strings

Control caracters and control strings are added in messages to be replaced by
a value provided by the plugin.

> With the [Kuchulem_Messages](Kuchulem-messages) plugin it is possible to 
> register custom caracters or strings for plugins.

There is no control carater nor string for this plugin

### Scripting

This plugin does not provide any scripting utilities.