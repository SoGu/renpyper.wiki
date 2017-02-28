# Properties

This page describes the API of the RenpyperProperty object in detail.

A Property describes one personality aspect of a character using a string value. E.g. a character may have a value of `blue` for the Property `eye color`. Properties are especially useful for making text more tailored towards the acting characters without having to know who that character is. For example:

    $ char1EyeColor = char1.prop('eye color').get()
    "She was staring at him with her [char1EyeColor] eyes."

## Creating a Property object
A Property object is created by calling the constructor:

    $ a = RenpyperProperty()

If you want to create a global Property that every character has, you should add the Property to the global Property dictionary:

    $ global_properties['body shape'] = RenpyperProperty(prop = 'muscular')

This creates a Property object and places it into the global dictionary for Properties. This dictionary is deep copied into every RenpyperCharacter that is created afterwards. So if you want to make a personality model, make sure to place a RenpyperCharacter definition after you have added all Properties to global_properties.

### Parameters when creating a Property object
A RenpyperProperty takes only one optional parameter: the property value:
- `prop` (default: `''`): string value. Is the string value to this property.

An example Property creation could look like:

    $ global_properties['eye color'] = RenpyperProperty(prop = 'dark')

This would give every character that is created afterwards dark eyes, if you forget to give them a more expressive eye color when defining the character.

## Interacting with Properties
### Getting the current Property value
Use one of the equivalent functions `get()` or `getValue()`. For example:

    $ char1Hair = char1.prop('hair').get()

A RenpyperCharacter adds a shortcut to achieve the same thing by providing the getProperty() function. The following line is equivalent to the line above:

    $ char1Hair = char1.getProperty('hair')

### Setting the Property's value
To set the Property to a value, use one of the equivalent functions `set()` or `setValue()`.

Parameters:
- `str` (required): This is the string value to which you want to set the Property value.

For example, if Larry would have a haircut you could do:

    $ larry.prop('hair').set('short')

A RenpyperCharacter adds a shortcut to achieve the same thing by providing the `setProperty()` function. The following line is equivalent to the line above:

    $ larry.setProperty('hair', 'short')