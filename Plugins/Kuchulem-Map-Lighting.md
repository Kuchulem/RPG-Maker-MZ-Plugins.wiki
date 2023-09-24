
```
Plugin    Kuchulem_MapLighting
Version   1.0.0
File      Kuchulem_MapLighting.js
```

This plugins provides mechanics to setup lighting in a map.

Lighting includes :
 - [global lighting](#global-lighting-and-area-lighting) : the light to apply 
 to the whole map. Evolves with the time passing.
 - [areas lighting](#global-lighting-and-area-lighting) : map areas can have 
 their own lighting. Evolves with the time passing.
 - [light sources](#light-sources-and-highlights) : sources of light that 
 lighten a dark area and can be toggled with a switch.
 - [highlights](#light-sources-and-highlights) : lighting that displays a
 bright colored light that can be toggled with a switch.
 - [player sight](#player-sight-and-player-light) : circle around the player 
 where opacity is modified to simulate night vision
 - [player light](#player-sight-and-player-light) : a light source that follows
 the player and is enabled or disabled from a switch

Those lightings relies on a database JSON file to be included in the `data` 
folder of your game.

With the data file, makers will define for each area a global lighting and 
areas lighting accordingly to in-game time and some light sources, highligts
 (colored lights) and player light (like provided by the player as if carrying
a torch or lamp) that will be activated from switches.

## Include

This plugins provides commands and methods to be used both in the editor or in other plugins.

### Dependencies

This plugins requires the following plugins :
 - [Base](Kuchulem-Base)
 - [Array extensions](Kuchulem-Array-Extensions)
 - [Events](Kuchulem-Events)
 - [Areas](Kuchulem-Areas)
 - [Game time](Kuchulem-Game-Time)

### Add the plugin

1. Copy the `Kuchulem_MapLighting.js` file in the `js/plugins` directory of your
   project.
2. Create a `MapsLighting.json` file, more information [here](#data-file)
3. In the RPG Maker MZ editor, open the plugin manager, double-clic on an 
   empty line and fetch the `Kuchulem_MapLighting` plugins

### Plugin structures

> In RPG Maker MZ data structures can be defined with the keyword `struct`. 
> They can be used in plugin parameters and plugin commands.

This plugin relies on a variety of structures to define the [plugin parameters](#plugin-parameters) or as parameters of the [commands](#commands).

#### `time` structure

The time structure (`struct<time>`) defines a specific time in the day, it is
usually mapped to a
[Kuchulem_GameTime_Time](Kuchulem-Game-Time#kuchulem_gametime_time-prototype)
prototype.

| Parameters | Type | attributes | Description |
| - | - | - | - |
| `Hours (hours)` | _number_ | _min value_: `0`, _max value_: `23` | The hours part of the time |
| `Minutes (minutes)` | _number_ | _min value_: `0`, _max value_: `59` | The minutes part of the time |

#### `color` structure

The color structure (`struct<color>`) defines a color, mostly for light.

The colors in this plugins are defined in RGBA (Red, Green, Blue and Alpha).

| Parameters | Type | attributes | Description |
| - | - | - | - |
| `Red (red)` | _number_ | _min value_: `0`, _max value_: `255` | The amount of red in the color |
| `Green (green)` | _number_ | _min value_: `0`, _max value_: `255` | The amount of green in the color |
| `Blue (blue)` | _number_ | _min value_: `0`, _max value_: `255` | The amount of blue in the color |
| `Alpha (alpha)` | _number_ | _min value_: `0`, _max value_: `1`, _decimals_: `2` | The opacity of the color |

#### `lightingStep` structure

The lightingStep structure (`struct<lightingStep>`) defines a lighting step in 
the map global lighting.

A lighting step represents the light color at a specific time in the day. By
setting multiple light steps in a map, it is possible to define a day/night
cycle for example.

| Parameters | Type | attributes | Description |
| - | - | - | - |
| `Time (time)` | _[struct&lt;time&gt;](#time-structure)_ | - | The specific time for this step |
| `Color (color)` | _[struct&lt;color&gt;](#color-structure)_ | - | The color of the ambiant light at the defined time. |

#### `playerSight` structure

The playerSight structure (`struct<playerSight>`) defines the radius and brightness of the player sight when the ambiant light is dark.

When the current light is opaque, the sight will crop a lighter circle to
that can be seen throught to reveal a small portion of the map.

| Parameters | Type | attributes | Description |
| - | - | - | - |
| `Radius (radius)` | _number_ | _min value_: `0` | The max distance the player can see in darkness.  |
| `Brightness (brightness)` | _number_ | _min value_: `0`, _max value_: `1`, _decimals_: `2` | How much the map around the player will be revealed.  |

#### `lightSource` structure

The lightSource structure (`struct<lightSource>`) defines an area where light have an impact on the map global lighting.

A light source can be a rectangle with sharp borders or a circle with gradient, the center being the lighter.

The light source will brighten the map on its position and apply a colored
light. It will be used to define light from streetlamps , candles, fireplaces,
etc.

A light source is activated or deactivated by a game switch.

| Parameters | Type | attributes | Description |
| - | - | - | - |
| `Name (name)` | _string_ | _optional_ | The name of the light source. |
| `Shape (shape)` | _combo (cricle, rectangle)_ | - | The shape of the light drawn |
| `Width or radius (width)` | _number_ | - | The width of the light source if it is a rectangle, its radius otherwise. |
| `Height (height)` | _number_ | - | The height of the light source if it is a rectangle. Not used for a circle. |
| `Brightness (brightness)` | _number_ | _min value_: `0`, _max value_: `1`, _decimals_: `2` | How much the map around the light will be revealed.  |
| `Highlight color (highlightColor)` | _[struct&lt;color&gt;](#color-structure)_ | - | The color of the light dropped by the light source. |
| `Switch (switch)` | _switch_ | - | The switch that activates or deactivates the light source. |

### Plugin parameters

> A plugin parameter is an argument that can be set to a plugin in the plugin 
> manager of the editor. The parameters are set only once, when the plugin is 
> included, and can be used all along the execution of the game.

This plugin has four parameters :

| Parameters | Type | Description |
| - | - | - |
| `Default global lighting (defaultLighting)` | _[struct&lt;lightingStep&gt;](#lightingstep-structure)[]_ | The list of [lightingSteps](#lightingstep-structure) that defines the global lighting. Can define a day/night cycle for example. See [Global lighting](#global-lighting) for more information. |
| `Default player sight (defaultPlayerSight)` | _[struct&lt;playerSight&gt;](#playerSight-structure)[]_ | The [playerSight](#playersight-structure) to be used by default in every map. Each map can also define a specific player sight. See [Player sight and player light](#player-sight-and-player-light) for more information. |
| `Player lights (playerLights)` | _[struct&lt;lightSource&gt;](#lightsource-structure)[]_ | Defines the list of [lightSources](#lightSource-structure) to be used as player lights. Thos lights will follow the player when activated. See [Player sight and player light](#player-sight-and-player-light) for more information. |

### Data file

This plugin does not rely on a data file.

## Usage

This plugins is mainly a configuration of lightings for each maps. The 
configuration is provided by the [plugin parameters](#plugin-parameters) and by
commands on events..

There are seveal mechanics implemented in the map lighting :
- Global lighting
- Light sources
- Player sight
- Player light

### light cycle

Global lighting is managed by a lighting cycle through an in-game day. The 
in-game time is managed by the [Game-Time plugin](Kuchulem-Game-Time).

This is made through [light steps](#lightstep) that defines the global (or area) light color at a precise time.

Light steps cycle day to day the global (or area) light color will evolve from one step to the next.

ie :
```mermaid
graph TD;
    A[Time: 5:00 - Color: 5, 0, 20, 0.4] --> B[Time : 6:30 - color: Color: 168, 168, 50, 0.3];
    B --> C[Time : 8:30 - color: 255, 255, 255, 0];
    C --> D[Time : 19:00 - color: 255, 255, 255, 0];
    D --> E[Time: 20:30 - Color 168, 50, 168, 0.3];
    E --> F[Time: 22:00 - Color 5, 0, 20, 0.4];
    F -- Day + 1 --> A;
```

### Global lighting

Global lighting defines the whole map lighting cycle. Everywhere on the map 
when their is not light source, this is the global lighting that will apply.

It is defined by the [`Default global lighting (defaultLighting)`](#plugin-parameters) parameter of the plugin. It can be overriden by the [`Set global lighting`](#commands) command in any map.

Consider it as the default lighting of the map that can create a day/night cycle.

### Light sources

Light sources will lighten the map on their range. They come with an highlight that will draw a colored hollow on the map.

It is defined by [Player sight](#player-sight-and-player-light) and [player lights](#player-sight-and-player-light) and by the [`Set light source`](#commands) command.

### Player sight and player light

The player sight will draw a circle around the player that slightly enlight the
area, witch is ideal to simulate night vision.

If the player is an [area](Kuchulem-Areas), it's sight will be circumscribed to
the area surface.

Player light is a [light source](#light-sources) that will change the player 
sight and display a colored light around the player.

Both will follow the player as he moves and both are croped by areas 
boundaries if the player is inside an [area](Kuchulem-Areas).

### Edtior

#### Commands

This plugin provides a list of command to configure lighting for a 
specific map.

| Command | Arguments | Description |
| - | - | - |
| `Set global lighting (setGlobalLighting)` | _[struct&lt;lightingStep&gt;](#lightingstep-structure)[]_ | Sets the global lighting for the current map. |
| `Set light source (setLightSource)` | _[struct&lt;lightSource&gt;](#lightsource-structure)_ | Sets a light source on the current event. The light source will be centered on the event and follow it. |
| `Set player sight (setPlayerSight)` | _[struct&lt;playerSight&gt;](#playerSight-structure)[]_ | Sets the player light radius and brightness for that map. |

#### Control caracters and strings

Control caracters and control strings are added in messages to be replaced by
a value provided by the plugin.

> With the [Kuchulem_Messages](Kuchulem-messages) plugin it is possible to 
> register custom caracters or strings for plugins.

There is no control caracter nor string for this plugin.

### Scripting

There is no API for the plugin.
