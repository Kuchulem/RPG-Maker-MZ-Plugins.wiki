
```
Plugin    Kuchulem_Events
Version   1.0.0
File      Kuchulem_Events.js
```

This plugin provides an events publisher that provides methods to register to an unregister from events that are triggerd during the game lifecycle.

> Events from this plugin are nothing like events in the RPG Maker MZ editor.
> 
> The events here are "things" that happens during the execution of the game, lile "The map has been refreshed" or "the spriteset has been loaded".

Events "happens" (are triggered) at specific moments of the execution of the 
game. With the `EventPublisher` a plugin developer can write code that reacts 
to those events.

## Include

This plugins provides methods to be used both in other plugins.

### Dependencies

This plugins requires the following plugins :
 - [Base](Kuchulem-Base)
 - [Array extensions](Kuchulem-Array-Extensions)

### Add the plugin

1. Copy the `Kuchulem_Events.js` file in the `js/plugins` directory of your
   project.
2. In the RPG Maker MZ editor, open the plugin manager, double-clic on an 
   empty line and fetch the `Kuchulem_Events` plugins

### Plugin parameters

> A plugin parameter is an argument that can be set to a plugin in the plugin 
> manager of the editor. The parameters are set only once, when the plugin is 
> included, and can be used all along the execution of the game.

This plugin has no parameter.

### Data file

This plugin does not depend on any file.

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

This plugin is specifically intended for scripting. One of its advantages is 
that is allows to write code that is triggered by the game execution without
overloading core classes.

#### Game objects

This plugin provides a `$eventsPublisher` game object that is used to register
and unregister to events.

> A game object in RMMZ is a constant variable that contains an object with
> properties and methods to be called in plugins or scripts.

##### methods

The `$eventsPublisher` object has three methods to manipulates events :

| Method | Return Type | Arguments | Description | Exemple |
| - | - | - | - | - |
| `on(event, publicher, callback)` | _void_ | `event` (_String_), `publicher` (_prototype_), `callback` (_Function_) | Registers a `callback` function to an `event` triggerd by a `publicher` instance. | `$eventsPublisher.on("beforeUpdate", Game_Map, onMapRefreshCallback);` |
| `off(event, publicher, callback)` | _void_ | `event` (_String_), `publicher` (_prototype_), `callback` (_Function_) | Unregisters a `callback` function from an `event` triggerd by a `publicher` instance. | `$eventsPublisher.off("beforeUpdate", Game_Map, onMapRefreshCallback);` |
| `publish(event, publisher)` | _void_ | `event` (_String_), `publisher` (_any_), `callback` (_Function_) | Publishes an `event` for a `publisher`. All callbacks registered for that event and the prototype of the publisher will be called. | `$eventsPublisher.publish("beforeUpdate", $gameMap);` |

#### Examples

```js

/**
 * A Quest class
 */
function Quest() {
   this.initialize(...arguments);
}

/**
 * Initializes the quest
 */
Quest.prototype.initialize = function(id, name, description) {
   this._id = id;
   this._name = name;
   this._description = description;
   this._completed = false;
}

/**
 * Sets a quest to completed
 */
Quest.prototype.complete = function() {
   this.completed = true;
   // When quest is completed lets trigger a "questComplete" event. the "this"
   // value refers the Quest object it self. The callbacks that are registered
   // to this event will receive the quest object as first parameter.
   $eventsPublisher.publish("questCompleted", this);
}

/**
 * Quest completed sprite
 */
function Sprite_QuestCompleted() {
   // initialise
   this.initialize(...arguments);
   // When a quest is completed show the sprite, we register the
   // "questCompleted" event from the "Quest" prototype and this will trigger
   // the onQuestComplete method.
   $eventsPublisher.on("questCompleted", Quest, this.onQuestComplete);
}

Sprite_QuestCompleted.prototype = Object.create(Sprite_QuestCompleted.prototype);
Sprite_QuestCompleted.prototype.constructor = Sprite_QuestCompleted;

/**
 * Initializes the qprite with default values
 */
Sprite_QuestCompleted.prototype.initialize = function() {
   Sprite.prototype.initialize.call(this);
   this._message = null;
   this.createBitmap();
   this.update();
};

/**
 * Triggered when a quest is completed
 */
Sprite_QuestCompleted.prototype.onQuestComplete = function(quest) {
   this._message = `You completed the "${quest.name}" quest`;
   this.show();
}

/**
 * Destroys the sprite if not needed anymore
 */
Sprite_QuestCompleted.prototype.destroy = function() {
   Sprite.prototype.destroy.call(this, ...arguments);
   // We do not need to listen to that event any longer so we unregister it.
   $eventsPublisher.off("questCompleted", Quest, this.onQuestComplete);
}

// ... everything needed to display the sprite

```