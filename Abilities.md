# Abilities
This page describes the API of the RenpyperAbility object in detail.

An Ability describes one personality aspect of a character using an integer value. E.g. a character may have a value of `1337` for the Ability `hacking`.

Abilities objects are best used if characters can "learn" this ability, because ability objects offer ways to encode "talent" as well as complex abilities (e.g. an ability being not only dependent on its value but also on other personality aspects). For example may one character have a higher talent and learn the ability `playing basketball` faster than another character, but the ability does not only depent on the ability's raw value, but also on how tall the player is.
If none of these additional features are what you need in a specific case, you would probably want to use a RenpyperTrait object instead.

## Creating a RenpyperAbility object
An Ability object is created by calling the constructor:

    $ a = RenpyperAbility()

If you want to create a global Ability that every character has, you should add the Ability to the global Ability dictionary:

    $ global_abilities['chess'] = RenpyperAbility()

This creates an Ability object and places it into the global dictionary for Abilities. This dictionary is deep copied into every RenpyperCharacter that is created afterwards. So if you want to make a personality model, make sure to place a RenpyperCharacter definition _after_ you have added all Abilities to global_abilities.

### Parameters when creating an Ability object
A trait object takes the following optional parameters on creation:
- `top`: integer value (`1000` by default). Is the highest allowed value for this Ability. If the value would become greater than `top` then it is set to `top` automatically instead. 
- `bottom`: integer value (`0` by default). Is the lowest allowed value for this Ability. If the value would become smaller than `bottom` then it is set to `bottom` automatically instead. `0` is a good choice im most cases.
- `value`: integer value (`0` by default). Is the standard value of the Trait. Should be overwritten when defining a character.
- `topName`: string value (`''` by default). Is the string that describes the positive (high) value of the Trait best. Could be `friendlyness` for the Trait `friendlyness`.
- `bottomName`: string value (`''` by default). Is the string that describes the negative (low) value of the Trait best. Could be `coldness` for the Trait `friendlyness`.
- `incdec`: function object (`incdecLinearAbility` by default). Is the function that handles incrementing or decrementing the value of the Trait. By default, the value gets changed linearly (e.g. increasing by 10 makes 33 out of 23).
- `mode`: Has to be `RENPYPER_MANUAL` if the Ability should not use the stanrard `incdecLinearAbility` function. Setting `mode` to `RENPYPER_LINEAR_ABILITY` sets `incdec` to `incdecLinear`, no matter what was passed as `incdec` argument.
- `base` (default = `1`): integer value. Is the base learning rate. It normally encodes how fast learning happens in this Ability compared to other abilities without having any special talent at all.
- `talent` (default = `0`): integer value. Is the talent value. The higher this parameter, the faster a character will learn this Ability.
- `influence` (`emptyAbilityInfluenceFunction` by default): function object: Is the function that encodes all the different influences on the ability. See the corresponding section for further details.

## Interacting with Abilites
### Getting the current Ability value
If you want to get the Ability value, use the `get()` function (this represents the real "ability" of a character).
If you want to get the raw value, without a call of the influence function, use `getRawValue()` instead (this doesn't represent an ability, just the raw value stored in the object).

Asking a RenpyperCharacter how good he is in playing chess could look like:

    $ a = Perry.ability('chess').get()

A RenpyperCharacter adds a shortcut to achieve the same thing by providing the `getAbility()` function. The following line is equivalent to the line above:

    $ a = Perry.getAbility('chess')

### Setting the Ability's value
To set a Trait to a specific value, call `set()` or `setValue()`. Both functions are equivalent.
Only use these functions for defining a RenpyperCharacter after creating it, but avoid using them within a game. Increasing the value with `learn()` is almost always better.

Parameters:
- `newValue` (required): integer value. Sets the raw value of the Ability to `newValue`. If `newValue` is bigger than its top value or smaller than its bottom value, then the value is set to top or bottom accordingly.

Setting a RenpyperCharacter's Ice Hockey skill could look like:

    $ Larry.ability('icehockey').set(56)

A RenpyperCharacter adds a shortcut to achieve the same thing by providing the `setAbility()` and `setAb()` functions. The following line is equivalent to the line above:

    $ Larry.setAbility('icehockey', 56)

### Changing an Ability's value
To smoothly change an Ability's value within a game, use the `learn()` function (`inc()` still works and does exactly the same, though). To increase the value use a positive integer, to decrease it use a negative integer as parameter.
The function takes care to never let the Ability _raw value_ become greater than `top` or smaller than `bottom` (a call to `get()` may give a value that is not within that range, though).

Parameters:
- `var` (required): This is the value that is passed to the `incdec` function. When using `incdecLinearAbility`, this is the value by which the Ability's value gets increased or decreased.

If a character learns to dance because of a lesson, you may do something like:

    $ Laura.ability('dance').learn(5)

A RenpyperCharacter adds a shortcut to achieve the same thing by providing the `learn()` function. The following line is equivalent to the line above:

    $ Laura.learn('dance', 5)

### Get bottom and top names
Use the functions `topName()` or `getTopName()` for retrieving the topName and `bottomName()` or `getBottomName()` for retrieving the bottomName.


### Writing a custom increment function
If a linear approach is not the perfect solution or you want to customize how learning works more, then you may consider writing your own increment function. The custom (linear) increment implementation for Abilities looks like:

    python:
        def incdecLinearAbility(current, toLearn, talent, base):
            return math.floor(current + toLearn * (talent + base))

The parameters this function must take:
- `current`: Is the current _raw_ value of the ability.
- `toLearn`: Is the effectiveness of the learning experience. The higher, the more effective was the learning (thus the more the Ability will increase).
- `talent`: The higher the talent, the faster this character learns.
- `base`: The higher the base number, the faster this ability is learned. Should almost always be added to `talent` so these two numbers can form some kind of learning speed.

### Setting and getting `base` and `talent` values
To get the `base` value, use `getBase()`.
To get the `talent` value, use `getTalent()`.

You should not set the base value after creating an object, it should be common to all characters and only depend on the ability itself, so there is no setBase function.

To set the `talent` value, use `setTalent()`. This function is best used when defining a character right next to the `setValue()` function, because those two values define a character's ability trait: the raw ability and the talent to learn that ability.

Parameters:
- `talent` (required): integer value.

A RenpyperCharacter adds a shortcut to get and set the talent value with its `setTalent()` and `getTalent()` functions.

### Writing a custom influence function
If you want to write your own custom influence function, you have to give your Abilities the name to a RenpyperCharacter so it can find this character in the `global_characters` dictionary. This is because if you want to make an Ability depend on other personality aspects of that character, the Ability has to know to which character it belongs. This may look like this:

    $ perry.ab('volleyball').setKey(perry.getName())

The result of an influence function is added to the raw value of the Ability, so it should return a positive value of the sum of all influences make the Ability greater, and a negative number otherwise.

An example influence function that encodes that taller people are better at playing basketball could look like:

    python:
        def basketballInfluenceFunction(key):
            return (global_characters[key].getTrait('size') - 180) / 5

Parameter:
- `key`: Is the name of the character this Ability belongs to. When looking for a personality entity for making your influence function, you should access this information by using `global_characters[key]`.