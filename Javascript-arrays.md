> Most of this article is adapted from the [JavaScript Arrays](https://www.w3schools.com/js/js_arrays.asp) article from [www.w3schools.com](https://www.w3schools.com) and the [Array](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/Array) article from [developer.mozilla.org](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/Array)
>
> The w3school and developer.mozilla.org webstites are very interresting sources
> of knowledge about javascript. Every javascript developer should check on them
> regularly.

An array enables the storage of multiple values in a single variable name.
```js
const heroes = ["Arthur Pendragon", "Alice Liddell", "Earthworm Jim"];
```

Storing related values is an array is relevant to avoid using multiple 
vars:
```js
let hero1 = "Arthur Pendragon";
let hero2 = "Alice Liddell"
let hero3 = "Earthworm Jim"
```
In the example above you store the same data, but what happens if you want to 
work on all values ? Or if you need to add programatically other heroes ?

# About the Array prototype

TL;DR

Arrays are objects (`Array` prototype instances) that have the following caracteristics :
- **Resizable**: Arrays can change size upon execution, when adding or removing an element.
- **Contains mixed data types**: They can contain mixed types of data: `const array = ["string", 1, 0.123, new Date(), {}, null, false]`. Keep in mind that in most case it is a bad practice.
- **Zero indexed**: Arrays indexes are positive integers starting with `0`. The string representation of integers (`"2"` or `'2'` for `2`) are acceptable.
- **Array-copy creates a shallow-copy**: This is actually true for all javascript objects. This means that modifying the instance of the data in the copied array will modify the instance in the original array.
- **Provides members to perform common operations**: an array is an object so it provides properties with info about the array and methods to manipulate its content.

> More precise and relevant information about principles like shallow-copy or 
> data types can be found on the net.

# Using arrays

The `Array` prototype comes with a lot of methods to manipulate data inside it.

For an exhaustive list and documentation refer to the 
array documentation from [MDN (Mozilla Developer Network) docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) for example.

## Creating an array

There are multiple ways to create an array, the most common and simple one is
using an array litteral:

```js
const heroes = ["Arthur Pendragon", "Alice Liddell", "Earthworm Jim"];
```
> The use of the keyword `const` is a good practice for arrays as a variable
> declared with the `const` keyword can not be ressigned.
>
> The elements of the array can be added, modified, reassigned and removed.
>
> Keep in mind that the `const` keyword does not defines a `constant array`
> witch could not be modified.

You can also use the keyword `new`:
```js
const heroes = new Array("Arthur Pendragon", "Alice Liddell", "Earthworm Jim");
```
> The array litteral and `new Array()` methods have the exact same result. The
> litteral way (`const a = []`) is considered better as it is more readable and
> have better execution speed.

## Manipulating the array

In the [About the Array prototype](#About-the-Array-prototype) part of this 
article I mentionned that arrays indexes are positive intergers starting with
`0`.

### Access an array element

To access an array element with its index (a positive integer). The first element has the index `0`.

```js
const heroes = ["Arthur Pendragon", "Alice Liddell", "Earthworm Jim"];
let hero = heroes[0]; // hero will contain "Arthur Pendragon"
let nextHero = heroes[1]; // nextHero will contain "Alice Liddell"
```

You can also use the `.at(index)` method:

```js
const heroes = ["Arthur Pendragon", "Alice Liddell", "Earthworm Jim"];
let hero = heroes.at(0); // hero will contain "Arthur Pendragon"
let nextHero = heroes.at(1); // nextHero will contain "Alice Liddell"
```

A negative number (bellow `0`) as index will count back from the end of the 
array:

```js
const heroes = ["Arthur Pendragon", "Alice Liddell", "Earthworm Jim"];
let hero = heroes.at(-1); // hero will contain "Earthworm Jim"
let nextHero = heroes.at(-2); // nextHero will contain "Alice Liddell"
```

### Array size

You can get the size (number of elements) of an array with the property `length`:

```js
const heroes = ["Arthur Pendragon", "Alice Liddell", "Earthworm Jim"];
let size = heroes.length; // 3
```

The `length` property is mutable, witch means it can be changed:

```js
const heroes = ["Arthur Pendragon", "Alice Liddell", "Earthworm Jim"];
heroes.length = 6;
let size = heroes.length; // 6
```

By resizing an array using length you will either create new `empty` elements
or remove existing elements:

```js
const heroes = ["Arthur Pendragon", "Alice Liddell", "Earthworm Jim"];
heroes.length = 6;
// heroes: ["Arthur Pendragon", "Alice Liddell", "Earthworm Jim", empty x 3]
heroes.length = 2;
// heroes: ["Arthur Pendragon", "Alice Liddell"]
```

`empty` elements are neither `null` nor `undefined`. The way they are managed
by methods or properties are unconsistent.

As we just saw it, they are taken in account in the size of the array. Accessing
an empty element from its index will return `undefined`.

```js
const heroes = ["Arthur Pendragon", "Alice Liddell", "Earthworm Jim"];
heroes.length = 6;
// heroes: ["Arthur Pendragon", "Alice Liddell", "Earthworm Jim", empty x 3]
let hero = heroes[4]; // undefined
hero = heroes.at(4); // undefined
```

In the other hand, a method like `.map()` simply ignores the empty elements.

> The `map(callback, [thisArg])` method creates a new array with the results
> of the `callback` function as elements.

```js
const heroes = ["Arthur Pendragon", "Alice Liddell", "Earthworm Jim"];
heroes.length = 6;
// heroes: ["Arthur Pendragon", "Alice Liddell", "Earthworm Jim", empty x 3]
let result = heroes.map(e => e + " is a hero");
// result: ["Arthur Pendragon is a hero", "Alice Liddell is a hero", "Earthworm Jim is a hero", empty x 3]
```

Refere to the methods documentation to verify how the methods you use will 
behave with `empty` elements.

### Add elements

There are multiple ways to add elements to an array.

#### array.push(element1, element2, ...)
The method `.push()` will add elements at the end of the array:

```js
// add an element to the end of an array
const heroes = ["Arthur Pendragon", "Alice Liddell", "Earthworm Jim"];
heroes.push("Lara Croft", "Axel Lidenbrock");
// heroes: ["Arthur Pendragon", "Alice Liddell", "Earthworm Jim", "Lara Croft", "Axel Lidenbrock"]
```

#### array.unshift(element1, element2, ...)
The method `.unshift()` will add elements at the begining of the array:

```js
// add an element to the end of an array
const heroes = ["Arthur Pendragon", "Alice Liddell", "Earthworm Jim"];
heroes.unshift("Lara Croft", "Axel Lidenbrock");
// heroes: ["Lara Croft", "Axel Lidenbrock", "Arthur Pendragon", "Alice Liddell", "Earthworm Jim"]
```

#### array.splice(start, deleteCount, element1, element2, ...)
The method `.splice()` can be used to add/replace/remove elements anywhere in an
array:

```js
// add an element to the end of an array
const heroes = ["Arthur Pendragon", "Alice Liddell", "Earthworm Jim"];
heroes.splice(1, 0, "Lara Croft", "Axel Lidenbrock"); // start at 1, remove 0 element
// heroes: ["Arthur Pendragon", "Lara Croft", "Axel Lidenbrock", "Alice Liddell", "Earthworm Jim"]
```

### Remove an element

Again, there are multiple ways to remove elements, depending on your need.

#### array.pop()
The `.pop()` method removes the last element of the array:

```js
// add an element to the end of an array
const heroes = ["Arthur Pendragon", "Alice Liddell", "Earthworm Jim"];
let lastHero = heroes.pop();
// heroes: ["Arthur Pendragon", "Alice Liddell"]
// lastHero: "Earthworm Jim"
```

#### array.shift()
The `.shift()` method removes the first element from the array:

```js
// add an element to the end of an array
const heroes = ["Arthur Pendragon", "Alice Liddell", "Earthworm Jim"];
let firstHero = heroes.shift();
// heroes: ["Alice Liddell", "Earthworm Jim"]
// firstHero: "Arthur Pendragon"
```

#### array.splice(start, deleteCount, element1, element2, ...)
The method `.splice()` can be used to add/replace/remove elements anywhere in an
array:

```js
// array.splice(start, deleteCount, element1, element2, ...)
// add an element to the end of an array
const heroes = ["Arthur Pendragon", "Alice Liddell", "Earthworm Jim"];
let removed = heroes.splice(1, 1); // start at 1, remove 1 element
// heroes: ["Arthur Pendragon", "Earthworm Jim"]
// removed: ["Alice Liddell"]
```

With the `.splice()` method you can also remove multiple elements:

```js
// array.splice(start, deleteCount, element1, element2, ...)
// add an element to the end of an array
const heroes = ["Arthur Pendragon", "Alice Liddell", "Earthworm Jim"];
let removed = heroes.splice(1, 2); // start at 1, remove 2 elements
// heroes: ["Arthur Pendragon"]
// removed: ["Alice Liddell", "Earthworm Jim"]
```

### Replacing elements

#### array[index] = element
Using the index of an element you can change that element directly:

```js
const heroes = ["Arthur Pendragon", "Alice Liddell", "Earthworm Jim"];
heroes[2] = "Lara Croft";
// hereos: ["Arthur Pendragon", "Alice Liddell", "Lara Croft"] 
```

As a javascript array can contain mixed types you can change an element by any
element of any type:

```js
const heroes = ["Arthur Pendragon", "Alice Liddell", "Earthworm Jim"];
heroes[2] = 9;
// heroes: ["Arthur Pendragon", "Alice Liddell", 9] 
```

#### array.splice(start, deleteCount, element1, element2, ...)
The `.splice()` method is a way to remove elements and replace them:

```js
// array.splice(start, deleteCount, element1, element2, ...)
const heroes = ["Arthur Pendragon", "Alice Liddell", "Earthworm Jim"];
let removed = heroes.splice(2, 1, "Axel Lindenbrock");
// heroes: ["Arthur Pendragon", "Alice Liddell", "Axel Lindenbrock"]
// removed: ["Earthworm Jim"]
```

With the `.splice()` method you can replace multiple elements:

```js
// array.splice(start, deleteCount, element1, element2, ...)
const heroes = ["Arthur Pendragon", "Alice Liddell", "Earthworm Jim"];
let removed = heroes.splice(1, 2, "Lara Croft", "Axel Lindenbrock"); // start at 1, remove 2 elements, add 2 elements
// heroes: ["Arthur Pendragon", "Lara Croft", "Axel Lindenbrock"]
// removed: ["Earthworm Jim"]
removed = heroes.splice(1, 2, "Alice Liddell"); // start at 1, remove 2 elements, add 1 element
// heroes: ["Arthur Pendragon", "Alice Liddell"]
// removed: ["Lara Croft", "Axel Lindenbrock"]
removed = heroes.splice(1, 1, "Lara Croft", "Axel Lindenbrock"); // start at 1, remove 1 element, add 2 elements
// heroes: ["Arthur Pendragon", "Lara Croft", "Axel Lindenbrock"]
// removed: ["Alice Liddell"]
```

### Iterating over an array

One of the main use of arrays is iterating over it.

> Iteration is the repitition of an algorithm over each element in a list of
> data, as an array

For this you will use the `for` and `while` loops or `array.forEach(callback, [thisArg])` method.

Those subject are better discussed [on the w3school for loop article](https://www.w3schools.com/js/js_loop_for.asp).

Here are some examples:

```js
const heroes = ["Arthur Pendragon", "Alice Liddell", "Earthworm Jim"];
// for statement
for (let i; i < heroes.length; i++) {
    let hero = heroes[i];
    // code
}

// for/in statement
for (let index in heroes) {
    let hero = heroes[index];
    // code
}

// for/of statement
for (let hero of heroes) {
    // code
}

// while statement
let i = 0;
while(i < heroes.length) {
    let hero = heroes[i];
    // code
    i++; // increase i by 1
}

// do/while statement
do {
    // Remove last element and store it
    let hero = heroes.pop();
    // code
} while (heroes.length > 0) // do it as long as there is an element in the array

// array.forEach
heroes.forEach((hero, index, array) => {
    // code
});
```

# Conclusion

In almost all programming languages arrays are a very convenient way of 
manipulating collections of data.

In javascript the `Array` prototype is very permissive and enhables many
features. Witch means it is very usefull and convenient. The drawbacks,
as in most javascript features, is that the developper will need to be
very carefull to keep is code consistant and maintainable.

With arrays you can store, manipulate and iterate over collections of
data. In the exemples above we stored a limited amount of elements, in
your programs the limit is the computer's memory.

To store very large amounts of data you will need to check other solutions.

## Good practices

Arrays are very convenient, but as said earlier, as it is very permissive you will have to be very carefull on your usage to keep your code readable, 
maintainable and efficient.

Here is a bunch of good practices to manipulate arrays.

### Use the array litteral

When you wish to create a new array, prefere the array litteral:

```js
const heroes = ["Arthur Pendragon", "Alice Liddell", "Earthworm Jim"];
// for empty arrays :
const emptyArray = [];
```

It is more readable than the `new Array()` method: the brackets (`[]`) are a
straightforward way to identify an array. It also has better execution speed.

### Keep content consistent

Althought arrays accept mixed-type elements try to be consistent in arrays, it
will be easier to read and to maintain.

This means that you should always take care to insert the same type of elements
in your arrays, weither they are `string`, `number`, or prototypes instances.

> The only exception for that rule is the use of tuples or records.
> [Tuples and records](https://en.wikipedia.org/wiki/Tuple) are a very specific
> kind of data that could be described as a sequence of consistent values.
>
> It is very much like a mathematical vector and coordinates are often stored
> as tuples (ie: `[2, 5]`) as are graph data (The example is an array containing
> tuples):
> ```js
> // Graph data for the 5 most inhabited cities in Europe (2018) from wikipedia
> const data = [
>     [ "Paris", 10 901 000],
>     [ "Madrid", 6 497 000],
>     [ "Barcelona", 5 494 000],
>     [ "Roma", 4 210 000],
>     [ "Berlin", 3 552 000]
> ];
> // Note that cities names and number are always at the same index
> // (0 for names, 1 for population) witch is necessary.
> ```
>
> Javascript doesn't provide a type for tuples but one can use arrays to 
> achieve that.

Event with tuples and record, if you need to store inconsistent types, ask
yourself if what you need is an object.

### Prefere methods over loops

Javascript arrays provide many methods that iterate over the array itself,
either they will return a new array, modify the array itself or just apply
an algorithm over the elements.

`Array` prototype methods have often better execution speed than loops:

```js
// update all elements from an array:
// With a loop
const newArray = [];
for (var i = 0; i < array.length; i++) {
    newArray.push(array[i] + " is a hero");
}
// with map()
array.map(element => element + " is a hero");

// Addition of all elements in a array
const numbers = [2, 4, 8, 1, 15];
// With a loop
let result = 0;
for (var i = 0; i < numbers.length; i++) {
    result += numbers[i];
}
// with reduce()
result = numbers.reduce((accumulator, value) => accumulator + value, 0);

```

Again see the array documentation from
[MDN (Mozilla Developer Network) docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
for example.