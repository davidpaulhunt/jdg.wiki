# Documentation
How-to use:
[[jdg|jdg]]
<https://github.com/davidpaulhunt/jdg/wiki/Documentation#is>[is]
<https://github.com/davidpaulhunt/jdg/wiki/Documentation#get>[get]
## jdg

After installing, you can use jdg anywhere by requiring it at the top of your file.
```js
var jdg = require('jdg');
```

## is

`jdg` exposes its helpers by default. This means you can simply call `is` using `jdg`:
```js
is.present(obj)

is.missing(obj)

is.object(obj)

is.array(array)

is.string(str)

is.empty(array)
```

## get