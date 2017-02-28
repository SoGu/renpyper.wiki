# Flags
This page describes the API of the RenpyperFlag object in detail.

A Flag describes one personality aspect of a RenpyperCharacter using a boolean value. E.g. a character may have a value of `True` for the Flag `was on mars`.

## Creating a Flag object

A Flag object is created by calling the constructor:

    $ a = RenpyperFlag()

If you want to create a global Flag that every character has, you should add the Flag to the global trait dictionary:

    $ global_flags['sees ghosts'] = RenpyperFlag()

This creates a Flag object and places it into the global dictionary for Flags. This dictionary is deep copied into every RenpyperCharacter that is created afterwards. So if you want to make a personality model, make sure to place a RenpyperCharacter definition _after_ you have added all Flags to global_flags.

### Parameters when creating a Trait object
A Flag object takes the following optional parameter on creation:

- `name` (default: `''`): string value. Is the name of the flag that can be used in dialogues.
- `val` (default: `None`): boolean value. Is the default value of the Flag. Should be set the the value that most RenpyperCharacters have for this Flag.

An example creation of a Flag object could look like:

    $ global_flags['was on mars'] = RenpyperFlag(name = 'was on mars already', val = False)

## Interacting with Flags
### Getting the current Flag value

You can either call the functions `get()` or `getValue()` as both of them are equivalent.

Asking a RenpyperCharacter if she was on Mars already could look like:

    $ wasCarolineOnMars = caroline.flag('was on mars').get()

A RenpyperCharacter adds a shortcut to achieve the same thing by providing the `getFlag()` function. The following line is equivalent to the line above:

    $ wasCarolineOnMars = caroline.getFlag('was on mars')

## Setting the Flag's value
To set a Trait to a specific value, call `set()` or `setValue()`. Both functions are equivalent.

Parameters:
- `newValue` (required): boolean value. This is the value to which you want to set the Flag.

After Caroline was travelling to mars, you could do the following:

    $ caroline.flag('was on mars').set(True)

A RenpyperCharacter adds a shortcut to achieve the same thing by providing the `setFlag()` function. The following line is equivalent to the line above:

    $ caroline.setFlag('was on mars', True)

As a shortcut `set()` is equivalent to `set(True)` and `unset()` is equivalent to `set(False)`.

## Getting the Flag's name
You can use the `getName()` function to achieve this. E.g.:

    $ a = caroline.flag('was on mars').getName()

or 

    $ a = global_flags['was on mars'].getName()