# Trait

This page describes the API of the Trait object in detail.

A Trait describes one personality aspect of a character using an integer value. E.g. a character may have a value of `42` for the Trait `curiosity`.

## Creating a Trait object
A trait object is created by calling the constructor:

    $ a = RenpyperTrait()

If you want to create a global trait that every character has, you should add the Trait to the global trait dictionary:

    $ global_traits['trust'] = RenpyperTrait()

This creates a Trait object and places it into the global dictionary for Traits. This dictionary is deep copied into every RenpyperCharacter that is created afterwards. So if you want to make a personality model, make sure to place a RenpyperCharacter definition _after_ you have added all traits to global_traits.

### Parameters when creating a Trait object
A trait object takes the following optional parameters on creation:
- `top`: integer value (`1000` by default). Is the highest allowed value for this Trait. If the value would become greater than `top` then it is set to `top` automatically instead. 
- `bottom`: integer value (`0` by default). Is the lowest allowed value for this Trait. If the value would become smaller than `bottom` then it is set to `bottom` automatically instead. `0` is a good choice im most cases.
- `value`: integer value (`500` by default). Is the standard value of the Trait. Should be overwritten when defining a character.
- `topName`: string value (`''` by default). Is the string that describes the positive (high) value of the Trait best. Could be `friendlyness` for the Trait `friendlyness`.
- `bottomName`: string value (`''` by default). Is the string that describes the negative (low) value of the Trait best. Could be `coldness` for the Trait `friendlyness`.
- `incdec`: function object (`incdecLinear` by default). Is the function that handles incrementing or decrementing the value of the Trait. By default, the value gets changed linearly (e.g. increasing by 10 makes 33 out of 23).
- `mode`: Has to be `RENPYPER_MANUAL` if the Trait should not use the stanrard `incdecLinear` function. Setting `mode` to `RENPYPER_LINEAR` sets `incdec` to `incdecLinear`, no matter what was passed as `incdec` argument.

An example creation of a Trait could look like:

    $ global_traits['angryness'] = RenpyperTrait(top = 1000, bottom = 0, topName = 'angry', bottomName = 'calm')

## Interacting with Traits
### Getting the current Trait value
You can either call the functions `get()` or `getValue()` as both of them are equivalent.

Asking a RenpyperCharacter how angry he is could look like:

    $ a = Larry.trait('angryness').get()

A RenpyperCharacter adds a shortcut to achieve the same thing by providing the `getTrait()` function. The following line is equivalent to the line above:

    $ a = Larry.getTrait('angryness')

### Setting the Trait's value
To set a Trait to a specific value, call `set()` or `setValue()`. Both functions are equivalent.
Only use these functions for defining a RenpyperCharacter after creating it, but avoid using them within a game. Increasing or decreasing the value with `inc()` is almost always better.

Parameters:
- `newValue` (required): integer value. Sets the value of the Trait to `newValue`. If `newValue` is bigger than its top value or smaller than its bottom value, then the value is set to top or bottom accordingly.

Setting a RenpyperCharacter's angryness value could look like:

    $ Larry.trait('angryness').setValue(396)

A RenpyperCharacter adds a shortcut to achieve the same thing by providing the `setTrait()` function. The following line is equivalent to the line above:

    $ Larry.setTrait('angryness', 396)

### Changing a Trait's value
To smoothly change a Trait's value within a game, use the `inc()` function. To increase the value use a positive integer, to decrease it use a negative integer.
The function takes care to never let the Trait value to become greater than `top` or smaller than `bottom`.

Parameters:
- `var` (required): This is the value that is passed to the `incdec` function. When using `incdecLinear`, this is the value by which the Trait's value gets increased or decreased.

If a RenpyperCharacter learns to cope better with her fear from spiders, you may call something like:

    $ Gretchen.trait('fear of spiders').inc(-30)

A RenpyperCharacter adds a shortcut to achieve the same thing by providing the `incTrait()` function. The following line is equivalent to the line above:

    $ Gretchen.incTrait('fear of spiders', -30)

### Get bottom and top names
Use the functions `topName()` or `getTopName()` for retrieving the topName and `bottomName()` or `getBottomName()` for retrieving the bottomName.

An example way of using those could be:

    $ montysMood = ''
    if monty.trait('angryness').get() > 500:
        $ montysMood = monty.trait('angryness').topName()
    else:
        $ montysMood = monty.trait('angryness').bottomName()
    "Monty looked [montysMood] while saying this."

### Writing a custom increment function
If a linear approach is not the perfect solution for your system, then you may consider writing your own increment function. The custom (linear) increment implementation looks like:

    python:
        def incdecLinear(var, val, top, bottom):
            return var + val

The `val` variable is the current value of the Trait, the `var` variable is the value for incrementing the Trait. `top` is the top value and `bottom` is the bottom value of that trait.

You may want to write your own function that converges towards the top and bottom values, making changes in the middle of the range bigger and changes on the edges smaller.

There is currently no way to explicitely get the top and bottom values as parameters, but this feature is planned for the future.

If you want to have an increment function that makes smaller steps, but also works linearly, you could write a function like:

    python:
        def incHalfValue(var, val, top, bottom):
            return val + math.floor(var/2)

And then you can plug the function into a Trait like this:

    $ a = RenpyperTrait(mode = RENPYPER_MANUAL, incdec = incHalfValue)

Calling the function `inc()` on this trait will now use your custom increment function.