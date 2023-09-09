Files located in the `data` directory of your project are JSON files containing data.

> JSON stands for **J**ava**s**cript **O**bject **N**otation. It is a lightweight and easy to read data structure that can be easly parsed in javascript and many other languages tobe converted in objects, dictionnaries or hashtables.   

Most of RPG Maker MZ data files are __array__ JSON files: they start with `[` and end 
with `]`.

In JSON format this means it contains an array. Each element is 
separated by a coma (`,`). ie:

```
[ element1, element2, element3, ... ]
```

> A JSON file may also be an __object__ JSON file, meaning it contains a single
> object (see below for information about JSON objects)

Each element for this JSON file is an object definition. It starts with `{`
and ends with `}`. Its is also composed of key / value pairs in the form
`"key": "value"` separated with a coma (`,`). An `object` is the description 
of a real life (or in-game) structure with properties (`keys`) and 
associated values (`values`).

The key is __always__ a string delimited by `"`, it is separated from value it holds by a `:`.

The value can be a string delimited by `"` (ie: `"some string value"`), a number
without delimiter (`0`, `3.14`), an object
delimited by `{` and `}` or an array of any type of values delimited by `[` and `]`.

Example:

```js
// Object JSON file

{ // open the object
    "name": "John Doe", // key = "name" value = "John Doe" 
    "age": 35, // key = "age" value = 35
    "statistics": { // key = "statistics" value = object
        "intelligence": 15,
        "wisdom": 14
        "charisma": 11,
        "strenght": 12,
        "agility": 12,
        "constitution": 8,
    },
    "inventory": [ // key = "inventory" value = list
        {
            "name": "Sword of nothing",
            "type": "weapon"
        }
    ]
} // close the object
```

```js
// Array JSON file

[ // opens the list (array)
    {  // opens the first object
        "id": 1,
        "name": "Sword of nothing",
        "powers": []
    }, // closes the first object
    {  // opens the second object
        "id": 2,
        "name": "Shiled of cowards",
        "powers": [
            {
                "name": "Cowardness",
                "desc": "The bearer can no longer fight because of fear"
            }
        ]
    } // closes the second object
] // closes the list
```