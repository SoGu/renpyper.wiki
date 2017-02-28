# Moods
This page describes the API for the RenpyperMood object in detail.

A Mood describes one personality aspect of a character using an integer value. It is very similar to a [[Trait|Traits]], with the difference that it offers a time hook. Moods are best used for values that change fast and all the time, like tiredness.

As a rule of thumb, if you want to change a Trait in almost every scene or event in your story, it's probably better to use a Mood instead. If your Trait should change with passing time, it's also better to use Moods. In every other case, stay with Traits.

## Creating a Mood object
A RenpyperMood object is created by calling the constructor:

    $ a = RenpyperMood()

If you want to create a global Mood that every character has, you should add the Mood to the global Mood dictionary:

    $ global_moods['tiredness'] = RenpyperMood()

This creates a Mood object and places it into the global dictionary for Moods. This dictionary is deep copied into every RenpyperCharacter that is created afterwards. So if you want to make a personality model, make sure to place a RenpyerCharacter definition _after_ you have added all Moods to `global_moods`.

### Parameters when creating a Mood object:
A RenpyperMood object takes the following optional parameters on creation:
- `top`: integer value (`1000` by default). Is the highest allowed value for this Mood. If the value would become greater than `top` then it is set to `top` automatically instead. 
- `bottom`: integer value (`0` by default). Is the lowest allowed value for this Mood. If the value would become smaller than `bottom` then it is set to `bottom` automatically instead. `0` is a good choice im most cases.
- `value`: integer value (`500` by default). Is the standard value of the Mood. Should be overwritten when defining a character.
- `topName`: string value (`''` by default). Is the string that describes the positive (high) value of the Mood best. Could be `friendlyness` for the Trait `friendlyness`.
- `bottomName`: string value (`''` by default). Is the string that describes the negative (low) value of the Mood best. Could be `coldness` for the Trait `friendlyness`.
- `incdec`: function object (`incdecLinear` by default). Is the function that handles _manual_ incrementing or decrementing the value of the Mood. By default, the value gets changed linearly (e.g. increasing by 10 makes 33 out of 23).
- `mode`: Has to be `RENPYPER_MANUAL` if the Mood should not use the stanrard `incdecLinear` function. Setting `mode` to `RENPYPER_LINEAR_MOOD` sets `incdec` to `incdecLinear`, no matter what was passed as `incdec` argument.
- `timeHook`: function object (`incdecLinear` by default). Is the function that is called automatically every time a RenpyperEvent is ended for every character in that event. If you want to use Moods, you should really provide a meaningful timeHook function. If you don't, RenpyperTraits would probably suit your needs better.
- `helper`: integer value (`0` by default). Is a parameter that is passed to the `timeHook` function and can be used there to further influence the behavior of the Mood over time.

An example creation of a Mood object could look like:

    python:
        def customTimeHook(current, time, helper):
            return current + (time * (helper + 1))

        global_moods['tiredness'] = RenpyperMood(top = 1000000, bottom = 0, topName = 'tired', bottomName = 'rested', timeHook = customTimeHook, helper = 5)

## Interacting with Moods
### Getting the current Mood value
You can either call the functions `get()` or `getValue()` as both of them are equivalent.

Asking a RenpyperCharacter how tired she is could look like:

    $ a = sarah.mood('tiredness').get()

A RenpyperCharacter adds a shortcut to achieve the same thing by providing the `getMood()` function. The following line is equivalent to the line above:

    $ a = sarah.getMood('tiredness')

### Setting a Mood's value
To set a Mood to a specific value, call `set()` or `setValue()`. Both functions are equivalent.
Only use these functions for defining a RenpyperCharacter after creating it, but avoid using them within a game. Increasing or decreasing the value with `inc()` is almost always better if you want to change the value manually (e.g. without using the `timeHook`).

Parameters:
- `newValue` (required): integer value. Sets the value of the Mood to `newValue`. If `newValue` is bigger than its top value or smaller than its bottom value, then the value is set to top or bottom accordingly.

Setting a RenpyperCharacter's tiredness to a specific value could look like:

    $ sarah.mood('tiredness').set(0)

A RenpyperCharacter adds a shortcut to achieve the same thing by providing the `setMood()` function. The following line is equivalent to the line above:

    $ sarah.setMood('tiredness', 0)

### Changing a Mood's value
To smoothly change a Mood's value within a game, use the `inc()` function. To increase the value use a positive integer, to decrease it use a negative integer.
The function takes care to never let the Trait value to become greater than `top` or smaller than `bottom`.

Parameters:
- `var` (required): This is the value that is passed to the `incdec` function. When using `incdecLinear`, this is the value by which the Mood's value gets increased or decreased.

If a RenpyperCharacter sleeps and her tiredness decreases because of that, you may do something like:

    $ Maria.mood('tiredness').inc(-1000)

A RenpyperCharacter adds a shortcut to achieve the same thing by providing the `incMood()` function. The following line is equivalent to the line above:

    $ Maria.incMood('tiredness', -1000)

### Get bottom and top names
Use the functions `topName()` or `getTopName()` for retrieving the topName and `bottomName()` or `getBottomName()` for retrieving the bottomName.

### Writing a custom increment function
This works in exactly the same way as with [[Traits|Traits]]. See there for a detailed description about how to write your own increment function.

### Writing a custom timeHook function
A `timeHook` is the function that is called automatically every time a RenpyperEvent is ended, but it can also be called manually or semi-manually in your game to simulate a time-flow (or a similar flow).

The `timeHook` function is a standalone function that takes exactly these three parameters (although you are free to not use some of them or set them to default values of course):
- `current` is the current value of the Mood as number.
- `time` is a variable that can be used to tell the timeHook how much time has passed.
- `helper` is the helper variable stored in the Mood object. It has no fixed purpose and can be used to customize the timeHook to the author's need.