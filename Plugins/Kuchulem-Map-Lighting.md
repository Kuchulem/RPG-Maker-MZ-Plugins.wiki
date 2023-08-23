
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

### Plugin parameters

> A plugin parameter is an argument that can be set to a plugin in the plugin 
> manager of the editor. The parameters are set only once, when the plugin is 
> included, and can be used all along the execution of the game.

This plugin has a single parameter :

| Parameters | Type | Description | Example |
| - | - | - | - |
| `Data file` | _string_ | The name of the data fie that holds the areas definition | `"MapsLighting.json"` |

### Data file

This plugin relies on a data file `MapsLighting.json`. You will have to 
create it and add it to the `data` directory of your project (where are located the RMMZ JSON data files).

> You can change the name of the data file with the plugin parameter `Data file (MapLighting)`. For convenience this documentation uses the `MapsLighting.json` name.

> If you are not familiar to JSON structure let's have a look to
> [JSON data structure](../Miscellaneous/JSON-data-structure)


That data file contains a list (array) of objects representing a room 
definition.

```js
[ // starts the list
    {  // starts definition of MapLighting with ID 1
        "mapId": 3,
        "playerLight": { // LightSource that follows the player
            "name": "",
            "shape": "circle", 
            "width": 6, 
            "height": 6, 
            "color": [100, 100, 255, 0.3], 
            "switch": 4 
        },
        "playerSight" : 6, // radius where the map is enlighted around the player
        "global": [ // LightSteps for map global lighting
            { "time": [6, 30], "color": [5, 0, 20, 0.8] },
            { "time": [8, 0], "color": [168, 168, 120, 0.5] },
            { "time": [9, 30], "color": [255, 255, 255, 0] },
            { "time": [18, 30], "color": [255, 255, 255, 0] },
            { "time": [20, 30], "color": [120, 120, 168, 0.5] },
            { "time": [22, 0], "color": [5, 0, 20, 0.8] }
        ],
        "areas": [ // AreaLightings for various map areas
            { 
                "areaName": "PlayerRoom",
                "steps": [ // LightSteps for area
                    { "time": [6, 30], "color": [5, 0, 20, 0.8] },
                    { "time": [8, 0], "color": [168, 168, 120, 0.5] },
                    { "time": [9, 30], "color": [255, 255, 255, 0] },
                    { "time": [18, 30], "color": [255, 255, 255, 0] },
                    { "time": [20, 30], "color": [120, 120, 168, 0.5] },
                    { "time": [22, 0], "color": [5, 0, 20, 0.8] }
                ]
            }
        ],
        "LightSources": [ // LightDrops in the map that enlight it
            { 
                "name": "LavaPit", 
                "x" : 3, "y": 5, 
                "shape": "rectangle", 
                "width": 9, "height": 7, 
                "color": [255, 255, 200, 1], 
                "switch": 2 
            }
        ],
        "highLights": [ // LightDrops in the map that color it
            { 
                "name": "FirePlace", 
                "x" : 6, "y": 6, 
                "shape": "circle", 
                "width": 2, "height": 2, 
                "color": [0, 255, 255, 0.4], 
                "switch": 1 
            }
        ]
    }, // ends definition of MapLighting with ID 1
    // other DATA goes there
] // ends the list
```

#### Data file objects

##### MapLighting

Defines the lighting in a map. The lighting includes global light, area light, player light and sight, light sources et highlights.

It has the following properties :

| Property | Type | Description | Exemple values |
| - | - | - | - |
| `mapId` | _Number_ | The ID of the map this MapLighting is defined for.  | `"mapId": 3` |
| `playerLight` | _[LightDrop](#lightdrop)_ | The light configuration aroud the player to simulate a torch or a lighting device.  | `"playerLight": {...}` |
| `playerSight` | _Number_ | The sight of vision of the player. Creates a circle around the player where the map is enlighted.   | `"playerSight": 6` |
| `global` | _[LightStep](#lightstep)[]_ | The list of [LightSteps](#lightstep) that defines the global lighting of the map | `"global": [{...}, {...}, ...]` |
| `areas` | _[AreaLighting](#arealighting)[]_ | The list of [AreaLightings](#arealighting) that defines the lighting of an area of the map | `"areas": [{...}, {...}, ...]` |
| `lightSources` | _[LightDrop](#lightdrop)[]_ | The list of [LightDrops](#lightdrop) that are scattered aroud the map and enlightens it. | `"lightSources": [{...}, {...}, ...]` |
| `highlights` | _[LightDrop](#lightdrop)[]_ | The list of [LightDrops](#lightdrop) that are scattered aroud the map and drop colored lights. | `"areas": [{...}, {...}, ...]` |

##### Color

The color is represented by an array of four values : `red`, `green`, `blue` and `alpha`.

ie :
```js
[255, 200, 168, 0.5]
// this is a color with the values : 
// red : 255, green : 200, blue : 168, alpha (opacity) : 0.5
```

##### Time

The time is represented by an array of two values : `hours` and `minutes`.

ie :
```js
[8, 30] // 08:30 (AM) 
[16, 15] // 16:15 or 04:15 PM
```

##### LightDrop

Defines a light source, an hightlight or the player light. The LightDrop objects are colored lights that are droped on the map and have a particular frame. They blend with the global or area lighting.

It have the following properties :

| Property | Type | Description | Exemple values |
| - | - | - | - |
| `name` | _String_ | The name of the light source.  | `"name": "ThroneRoomNorthEastTorch"` |
| `x` | _Number_ | The X coordinate of the LightDrop.  | `"x": 3` |
| `y` | _Number_ | The Y coordinate of the LightDrop.  | `"y": 5` |
| `shape` | _String_ | The shape of the light source (accepts `"rectangle"` or `"circle"`).  | `"shape": "circle"` |
| `width` | _Number_ | The width (or diameter) of the LightDrop.  | `"width": 2` |
| `height` | _Number_ | The height of the LightDrop (ignored is `"shape": "circle"`).  | `"height": 3` |
| `color` | _[Color](#color)_ | The color of the LightDrop. Due to the blend method the color have very low impact. | `"height": 3` |
| `switch` | _Number_ | The ID of the switch that will be used to define if the light source or hightlight is on (ON when swtich is ON).  | `"switch": 10` |

> In the case of player lights the `name` property of the LightDrop is unused, you can set it to
> empty (`"name": ""`), null (`"name": null`) or even not define it at all.

##### AreaLighting

An area lighting is a list of [LighSteps](#lightstep) that defines an area's 
lighting.

It can be used to define a closed room in the map that has its own lighing pattern.

It have the following properties :

| Property | Type | Description | Exemple values |
| - | - | - | - |
| `areaName` | _String_ | The name of the target [areas](Kuchulem-Areas).  | `"areaName": "GlowingMushroomsCave"` |
| `steps` | _[LightStep](#lightstep)[]_ | The [LightSteps](#lightstep) for this particular area.  | `"steps": "[{...}, {...}, ...]"` |

##### LightStep

Defines the lighting for the whole map (global) or for an [area](Kuchulem_Areas) at a given time.

Light steps depends on a time of the day, they will cycle every day.

| Property | Type | Description | Exemple values |
| - | - | - | - |
| `time` | _[Time](#time)_ | The in-game time for that light step.  | `"time": [9, 45]` |
| `color` | _[Color](#color)_ | The light color for that light step.  | `"color": [5, 0, 20, 0.4]` |

## Usage

This plugins is mainly a configuration of lightings for each maps. The 
configuration is provided by the [data file](#data-file).

There are seveal mechanics implemented in the map lighting :
- Global lighting
- Areas lighting
- Light sources
- Highlights
- Player sight
- Player light

### Light cycle

Global lighting and area lighting are managed by a lighting cycle through an 
in-game day. The in-game time is managed by the [Game-Time plugin](Kuchulem-Game-Time).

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

### Global lighting and Area lighting

Global lighting defines the whole map lighting cycle. Everywhere on the map where no area lighting is defined this is the global lighting that will apply.

It is defined by the `global` property of a [MapLighting](#maplighting) entry of the [data file](#data-file). Consider it as the default lighting of the map.

Areas lighting works as global lighting but restricted to an area defined throught the [Kuchulem Area](Kuchulem-Area) plugin. Only the tiles, event and players present in the area perimeter will receive this lighting.

If lighting is defined globally and for the area, the area lighting replaces the global lighting on the area's surface.

### Light sources and highlights

Light sources will lighten the map on their range. Due to their blending mode
Their colors have a very low impact on the map.

On the other hand, highlights will draw a colored hollow on the map.

Both are defined by [LightDrops](#lightdrop) and can be combined to create 
interesting light effects.

ie : set a light source around a torch and add a redish tone at the same location.

### Player sight and player light

The player sight will draw a circle around the player that slightly enlight the
area, witch is ideal to simulate night vision.

If the player is an [area](Kuchulem-Areas), it's sight will be circumscribed to
the area surface.

Player light is a [LightDrop](#lightdrop) that will act as a combination of [light source and hightlight](#light-sources-and-highlights) that will follow the player.

### lightDrops and areas

The [LightDrop](#lightdrop) object is used to define light sources but also highlights and
player lights.

If a LightDrop (wether a light source, highlight or player light) is positionned inside and area it will be circonscripted to that area.

### Commands

This plugin does not provide any command

### Scripting

Unless for contributing there is no API for the plugin.