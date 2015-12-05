How-to use:

[`jdg`](https://github.com/davidpaulhunt/jdg/wiki/Documentation#jdg)
[`is`](https://github.com/davidpaulhunt/jdg/wiki/Documentation#is)
[`get`](https://github.com/davidpaulhunt/jdg/wiki/Documentation#get)
## jdg

After installing, you can use jdg anywhere by requiring it at the top of a file
```js
var jdg = require('jdg');
```
**Methods**
```js
jdg.hasKey(object, key)
// returns true if object[key] is present; shorthand for is.present(object[key])

jdg.hasKeys(object, keys, [exact=false], [unsortable=false])
// returns true if all keys are found in object
// pass exact=true if the object should contain only the keys provided
// pass unsortable=true if the keys should be in a specific order

jdg.hasValue(object, value, [sortable=true])
// returns true if a value in object matches the value given
// if value is an array, it is sorted; pass sortable=false if
// the order of the elements in value is meaningful

jdg.objectsAreAlike(object, source, [exact=false])
// returns true if each source[key] matches object[key]
// pass exact=true if the keys in source are the only
// keys that should exist in object

jdg.isInArray(array, target, [sortable=true])
// returns true if target matches an element in array
// pass sortable=false if the ordering of the elements
// in target are meaningful

jdg.arraysAreAlike(array, source, [sortable=true])
// returns true if array and source contain the same elements
// pass sortable=false if order is meaningful
```

## is

`jdg` exposes its helpers by default. This means you can simply call `is` using `jdg.is`

**Methods**
```js
jdg.is.present(obj)
// returns true unless obj is null or undefined

jdg.is.missing(obj)
// returns true if obj is null or undefined; shorthand for !is.present

jdg.is.object(obj)
// returns true if obj is a plain object

jdg.is.array(array)
// returns true if array is an array

jdg.is.string(str)
// returns true if str is a string

jdg.is.empty(array)
// returns true if an array is empty
```

## get

`jdg` exposes its helpers by default. This means you can simply call `get` using `jdg.get`

**Methods**
```js
jdg.get.keys(obj)
// returns an array of keys in obj if obj is a plain object
```