# Characters
This page describes the API of the RenpyperCharacter object in detail.

A RenpyperCharacter is the main entity that an author has to deal with. Stories consist of interacting characters, therefore a character provides a wide variety of functionality.

## Creating a RenpyperCharacter object
Ren'Py offers its own character object, however, this Ren'Py character does not have enough functionality, so renpyper uses it's own character implmementation.

To create a RenpyperCharacter object, call its constructor:

    $ larry = RenpyperCharacter()

_Important_: **Don't** place RenpyperCharacter objects into `global_characters` as this happens **automatically** when creating a RenpyperCharacter object, **if** you give the character a name when creating it.

Therefore, even this would be also possible:

    $ RenpyperCharacter(name = 'Monty Python')

This character would be accessible through

    $ monty = global_characters['Monty Python']

### Parameters when creating a RenpyperCharacter object
A RenpyperCharacter object takes the following optional parameters on creation:
- `name` (optional, although strongly recommended): string value. This is the name of the character that identifies it within renpyper. No two characters are allowed to have the same name. This variable can be used to save the name of characters, if you want more sophisticated naming (nicknames, first names, last names, titles etc.), look into [[Properties|Properties]].
- `col`: Color value. This is the same value as when creating a Ren'Py character, e.g. `"#000000"`.
- `player` (False by default): Boolean value. True if this character is the player character, False if it is an NPC. Could be used in an event system to determine if there should be text displayed on the screen or not.

All the personality model entities (like Traits, Moods, Properties etc.) are copied into the character automatically. Every global dictionary (like `global_traits` or `global_abilities`) is copied into the RenpyperCharacter object automatically.

## Interacting with RenpyperCharacters
### The Ren'Py character object
Every RenpyperCharacter also has a reference to a corresponding Ren'Py object in its `rc_` member variable. This should enable the author to write dialogue without making it more complicated than when using Ren'Py without renpyper.

    $ larry = RenpyperCharacter(name = 'Larry', col = "#dedbef")
    $ a = larry.rc_
    a "Now larry says something as if he would have been a normal Ren'Py character."

### Getting `name` and `player` variables
For getting a player name, use the `getName()` function.
You should not set a name while a game runs. If you want to do that, better use [[Properties|Properties]] instead of the `name` variable.

    $ larrysName = larry.getName()

For getting the player status, use `isPlayer()`. Returns `True` if the character is a player character and `False` if the character is an NPC.

    $ isPlayerChar = larry.isPlayer()

### Using the resource path
If you want to show images depending on the character, you might have to specify a directory path where Ren'Py has to look for these images. For example, if you have a generic event between any two characters, you still might want to show their corresponding images. You can do that by setting a resource path with `setPath()`:

    $ monty.setPath('lily/')

You can retrieve that path by using `getPath()`:

    $ char1Images = char1.getPath()

Defining images depending on these path variables has to use [DynamicImages](https://www.renpy.org/doc/html/displayables.html#DynamicImage) instead of Images:

    image c neutral = DynamicImage('[char1Images]neutral.png')

### Traits
For getting a trait value, use `getTrait()`.

    $ montysLazyness = monty.getTrait('lazyness')

For setting a trait value, use `setTrait()`.

    $ monty.setTrait('lazyness', 55)

For getting a reference to the underlying RenpyperTrait object, use `trait()`.

    $ montysLazynessTrait = monty.trait('lazyness')

### Flags
For getting a flag value, use `getFlag()`.

    $ wasMontyInJerusalem = monty.getFlag('was in Jerusalem')

For setting a flag value, use `setFlag()` or `unsetFlag()`.

    $ monty.setFlag('was in Jerusalem')

For getting a reference to the underlying RenpyperFlag object, use `flag()`.

    $ wasMontyInJerusalemTrait = monty.flag('was in Jerusalem')

### Properties
For getting a property value, use either `getProperty()` or `getProp()`.

    $ montysNickname = monty.getProp('nickname')

For setting a property to a value, use `setProperty()` or `setProp()`.

    $ monty.setProp('nickname', 'monty')

For getting a reference to the underlying RenpyperProperty object, use `property()` or `prop()`.

    $ montysNicknameProperty = monty.property('nickname')

### Abilities
For getting an ability value, use either `getAbility()` or `getAb()`.

    $ montyBasketball = monty.getAb('basketball')

For letting a character learn an ability, use `learn()`.

    $ monty.learn('basketball', 3)

For setting the ability's raw value, use `setAbility()` or `setAb()`.

    $ monty.setAbility('basketball', 42)

For getting a character's talent value, use `getTalent()`.

    $ montysBasketballTalent = monty.getTalent("basketball")

For setting a character's talent value, use `setTalent()`.

    $ monty.setTalent('basketball', 0.3)

For getting a reference to the underlying RenpyperAbility object, use `ability()` or `ab()`.

    $ montyBasketballAbility = monty.ab('baskelball')

### Moods
For getting a mood value, use `getMood()`.

    $ montysTiredness = monty.getMood('tiredness')

For setting a mood value, use `setMood()`.

    $ monty.setMood('tiredness', 50)

For increasing or decreasing a mood value, use `incMood()`.

    $ monty.incMood('tiredness', 10)

For getting a reference to the underlying RenpypyerMood object, use `mood()`.

    $ montysTirednessMood = monty.mood('tiredness')

## Goals
If you want your character to have complex goals and that your characters try to pursue that goals, you have to use the RenpyperEvent classes for big parts of your script, and you have to give your characters goals. Look into the corresponding documentation for more information on goals and events.

For adding a goal to a RenpyperCharacter, use `addGoal()`.

Parameters:
- `goal` (required): Goal object.
- `name` (required): String value. This is the name by which the goal is put into the goals dictionary within the RenpyperCharacter object.

For example:

    $ monty.addGoal(getPositionOfTeacher, 'become teacher')

For getting a reference to the goal object, use `goal()`.

    $ montysTeacherGoal = monty.goal('become teacher')

## Creating a random character
If you want to create a character completely at random, you can use the RenpyperCharacter's `randomize()` function.

For a later release there is an advanced version of this randomization algorithm planned that also takes correlation between entities in account - up until now, a character is only created completely at random.

Parameters:
- `allowedProperties` (required): This is a dictionary of Python lists. There must be one dictionary entry for every property that the character has. Every entry should be a list of all possible values of that property.

An example random character can be created like this:

    python:
        allowedProperties['eye color'] = ['black', 'blue', 'brown', 'green']
        allowedProperties['hair'] = ['long', 'short', 'very short', 'very long']
        randomChar = RenpyperCharacter(name = 'Random Character')
        randomChar.randomize(allowedProperties)

Now, all parts of the character model are randomized. However, goals can not be randomized at the moment and would have to be added manually.