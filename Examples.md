Examples for:

[`jdg`](https://github.com/davidpaulhunt/jdg/wiki/Documentation#jdg)
[`is`](https://github.com/davidpaulhunt/jdg/wiki/Documentation#is)
[`get`](https://github.com/davidpaulhunt/jdg/wiki/Documentation#get)
## jdg

```js
jdg.hasKey({foo: "bar"}, "foo") // true
jdg.hasKey({foo: "bar"}, "bar") // false

jdg.hasKeys({foo: "bar", hello: "world"}, ["foo"]) // true
jdg.hasKeys({foo: "bar", hello: "world"}, ["foo", "hello"]) // true
jdg.hasKeys({foo: "bar", hello: "world"}, ["foo"], true) // false
jdg.hasKeys({foo: "bar", hello: "world"}, ["foo", "hello"], true) // true

// coming soon
jdg.hasValue(object, value, [sortable=true])

jdg.objectsAreAlike(object, source, [exact=false])

jdg.isInArray(array, target, [sortable=true])

jdg.arraysAreAlike(array, source, [sortable=true])
```

## is

```js
jdg.is.present(null) // false
jdg.is.present(23) // true

jdg.is.missing("hello") // false
jdg.is.missing(null) // true
var foo;
jdg.is.missing(foo) // true

jdg.is.object({}) // true
jdg.is.object({foo: "bar"}) // true
jdg.is.object([1,2]) // false

// coming soon
jdg.is.array(array)

jdg.is.string(str)

jdg.is.empty(array)
```

## get

```js
jdg.get.keys({}) // []
jdg.get.keys({foo: "bar", hello: "world"}) // ["foo","hello"]
```