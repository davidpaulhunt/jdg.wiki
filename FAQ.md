#### Can I contribute to jdg?
Absolutely! Feel free to open an issue or add a new feature. You can find information on both in the [README](https://github.com/davidpaulhunt/jdg/blob/master/README.md).

#### Is jdg tested?
Yes, jdg has an ever growing test suite that uses [Mocha](https://mochajs.org/) and [Should.js](http://shouldjs.github.io/).

#### Why did you publish jdg?
jdg grew out frustration with API results not being in any specific order either due to Promises or timestamps. Using jdg ensures that our tests still pass when we receive the correct response, regardless of ordering or changes in certain fixtures.

#### How can using jdg help me?
Let's say you update a user. Now you're testing a collection route, say `GET /users`, and the order is not certain. You can use `jdg.isInArray(users, updatedUser)` to ensure the new version of the user is being returned within the collection.

jdg's helpers can be useful and clear, too. For instance, checking whether a variable is `null` or _undefined_ is much shorter with jdg. Generally, you would do this with `(someObject == null || typeof someObject == 'undefined')`. A common mistake is to assume that `!someObject` works for both `null` **and** _undefined_ (it does not), but jdg will check for both with `jdg.is.missing(someObject)`. It's just clearer and simpler.

#### Is jdg special or unique?
There are some great libraries that can do _similar_ things, [lodash](https://lodash.com/) is my favorite. However, jdg is a much smaller tool and uses very simple, clear language with context in mind so that reading the code maker more sense.

For example `if (jdg.is.string('hello world')) {}` and `while(jdg.isInArray(things, thing1)) {}`.