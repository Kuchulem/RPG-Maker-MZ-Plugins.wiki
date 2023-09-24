
```
Plugin    Kuchulem_GameTime
Version   1.0.0
File      Kuchulem_GameTime.js
```

This plugin adds in-game time to the project.

It adds a `$gameClock` game object that manages the in-game time, methods and commands to manipulate time.

You will use it throught commands in the editor and througt the game object in scripts.

## Include

### Dependencies

This plugins requires the following plugins :
 - [Base](Kuchulem-Base)
 - [Array extensions](Kuchulem-Array-Extensions)
 - [Events](Kuchulem-Events)

### Add the plugin

1. Copy the `Kuchulem_GameTime.js` file in the `js/plugins` directory of your
   project.
2. In the RPG Maker MZ editor, open the plugin manager, double-clic on an 
   empty line and fetch the `Kuchulem_GameTime` plugins

### Plugin parameters

> A plugin parameter is an argument that can be set to a plugin in the plugin 
> manager of the editor. The parameters are set only once, when the plugin is 
> included, and can be used all along the execution of the game.

This plugin has a single parameter :

| Parameters | Type | Description | Example |
| - | - | - | - |
| `Variable storing minutes (minutesVariableId)` | _variable_ | The game variable that will store the minutes | `001 Minutes` |
| `Variable storing hours (hoursVariableId)` | _variable_ | The game variable that will store the hours | `002 Hours` |
| `Variable storing days (daysVariableId)` | _variable_ | The game variable that will store the days | `003 Days` |
| `Frames for an in-game minute (framesPerMinute)` | _Number_ | The number of frames in an in-game minutes. Changing this parameter will result in longer minutes. | `60` |
| `Minutes display span (displaySpan)` | _Number_ | Sets the minutes display span. Reprents the number of minutes for the clock display to change. ie: if set to 1, the clock will change on every minute and display 8:00, 8:01, etc. If set to 15 will display 8:15, 8:30, etc. | `15` |

### Data file

This plugin does not use a data file.

## Usage

### Editor

#### Commands

| Command | Arguments | Description |
| - | - | - |
| `start` | - | Starts the in-game clock |
| `pause` | - | Pauses the in-game clock |
| `resume` | - | Resumes the in-game clock |
| `setMinutes` | `Minutes (minutes)` (_Number_) | Sets the clock's minutes |
| `setHours` | `Hours (hours)` (_Number_) | Sets the clock's hours |
| `setDays` | `Days (days)` (_Number_) | Sets the clock's days |
| `addMinutes` | `Number of minutes (nbMinutes)` (_Number_) | Will add nbMinutes to the minutes for the in-game time. Can add a negative number of minutes to descrease the time. If the minutes drops bellow 0 or rise above 59, the hours will change accordingly. |
| `addHours` | `Number of hours (nbHours)` (_Number_) | Will add nbHours to the hours for the in-game time. Can add a negative number of hours to descrease the time. If the hours drops bellow 0 or rise above 23, the days will change accordingly. (Days bellow 1 will be set to 1, see `setDays` command) |
| `addDays` | `Number of days (nbDays)` (_Number_) | Will add nbDays to the days for the in-game time. Can add a negative number of days to descrease the time. If the days drops bellow 1 they will be set to 1, as days count can't be 0 or negative. |

#### Control caracters and strings

Control caracters and control strings are added in messages to be replaced by
a value provided by the plugin.

> With the [Kuchulem_Messages](Kuchulem-messages) plugin it is possible to 
> register custom caracters or strings for plugins.

| Control | Parameter | Description | Example |
| - | - | - | - |
| `\Time` | - | Displays the in-game time using the display span | `It's \Time.` displays `It's 08:00` |
| `RealTime` | - | Displays the in-game time without the display span | `It's \RealTime` displays `It's 08:03` |

### Scripting

#### `Kuchulem_GameTime_Time` prototype

This prototype represents a time (hours and minutes)

```js
// Creates time for 23:45
const time = new Kuchulem_GameTime_Time(23, 45);
```

##### Properties

| Property | Type | Description | Readonly |
| - | - | - | - |
| `hours` | _Number_ | The hours part of the time.  | ✔️ |
| `minutes` | _Number_ | The minutes part of the time.  | ✔️ |

##### Methods

| Method | Return Type | Arguments | Description | Exemple |
| - | - | - | - | - |
| `toMinutes()` | _Number_ | - | Converts the time to a number of minutes. | `const minutes = time.toMinutes();` |

#### `Kuchulem_GameTime_Clock` prototype

This prototype represents the game clock (days, hours and minutes) of the game.
It manipulates the time of the game.

##### Properties

| Property | Type | Description | Readonly |
| - | - | - | - |
| `days` | _Number_ | The days part of the clock.  | ✔️ |
| `hours` | _Number_ | The hours part of the clock.  | ✔️ |
| `minutes` | _Number_ | The minutes part of the clock.  | ✔️ |
| `framesPerMinute` | _Number_ | The frames per minute configuration of the clock.  | ✔️ |
| `paused` | _boolean_ | True is the clock is paused.  | ✔️ |

##### Methods

| Method | Return Type | Arguments | Description | Exemple |
| - | - | - | - | - |
| `time()` | _[Time](#kuchulemgametimetime-prototype)_ | - | Gets the time of the day (in-game), using the [Minutes display span](#plugin-parameters) parameter. | `const time = $gameClock.time();` |
| `realTime()` | _[Time](#kuchulemgametimetime-prototype)_ | - | Gets the time of the day (in-game) without using the [Minutes display span](#plugin-parameters) parameter. | `const realTime = $gameClock.realTime();` |
| `setMinutes(minutes)` | _void_ | `minutes` (_Number_) | Sets the minutes part of time of the date. | `$gameClock.setMinutes(30);` |
| `setHours(hours)` | _void_ | `hours` (_Number_) | Sets the hours part of time of the date. | `$gameClock.setHours(21);` |
| `setDays(days)` | _void_ | `days` (_Number_) | Sets the days part of time of the date. | `$gameClock.setDays(5);` |

#### $gameClock Game objects

This plugin provides a `$gameClock` game object that implements the `Kuchulem_GameTime_Clock` class.

> A game object in RMMZ is a constant variable that contains an object with
> properties and methods to be called in plugins or scripts.

#### Clock sprite

With the plugin a `Sprite_Clock` is provided to display the day, hours and minutes of the date.

It is displayed on the bottom left part of the screen when on a map.

The `Minutes display span (displaySpan)` parameter will define how minutes are displayed on that clock. If the parameter is set to `1`, every minute will be displayed (`8:00`, `8:01`, `8:02`, `8:03`). If set to any other value it will display only the minutes that are divisable by that value (for `13` : `8:00`,`8:13`,`8:26`,`8:39`,`8:52`). If the value is `0` or bellow, the value `1` will be used.