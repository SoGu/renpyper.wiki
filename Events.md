# Events
This page describes the API of the RenpyperEvent object in detail.

If you want to use generic events that can happen with any character involved, then RenpyperEvents may be the correct thing to use.

## Creating a RenpyperEvent
Use the constructor when creating a new RenpyperEvent:

    $ genericDialogue = RenpyperEvent()

Parameters:
- `duration`: integer. This value may set the event's duration. This variable can be used to track time or progress.
- `name`: string. Name of the Event.
- `label`: The name of the Ren'Py label to the event. Can be used to jump to the corresponding Ren'Py section.

## Interacting with an event
You should always start an event manually with its start function. In this function call you define the characters acting in this event.

    $ characterList = [Alice, Bob]
    $ genericDialogue.start(characterList)

Parameters:
- `listOfCharacters` (required): list of RenpyperCharacter objects. This list defines the acting characters within this event.

When the event ends, call `end()`.

    $ genericDialogue.end()

## Statistic information
The event object keeps a few pieces of statistic information to be accessed and used by the author:

- `hasOccured()`: Returns `True` if the event has already occured in this game and `False` otherwise.
- `occurences()`: Returns how often the event has already occured in this game.
- `resetOccured()`: Sets the number of occurences to `0` or to the provided parameter manually.
- `isActive()`: Returns `True` if `start()` has been called, but not yet `end()` and `False` otherwise.

## Effects
Events allow to apply effects to all characters within this event. The workflow for this is to first add effects to the event, and then call `applyEffects()` when the event is running. This can be used for extensive simulation purposes where an event can happen without the player noticing anything about it. For example, to characters may talk to each other and therefore change their opinion about it each other, but this only happens in the background and the player won't see it. This can give your game world a more alive feeling.

To add an effect to an event, you have to define an effect function that takes the name of a character as input. This function should simulate the effect that the event has on that particular character.

    python:
        def effectOfEventTraining(character):
            global_characters[character].trait('experience').inc(1)
            global_characters[character].mood('fitness').inc(-10)

Then, add this effect to the event:

    $ eventTraining.addEffect(effectOfEventTraining)

Parameters:
- `effect`: function object. This is the effect to be added to the event.
- `character`: number. If this number is given, the effect only applies to this character in the character list that you have passed to the `start()` function. So if an effect should only apply to the first character, this parameter should be set to `0` (indexes start at `0`, not at `1`).

### Applying effects
While an event is running, you can call `applyEffects()` anytime to apply all the added effects to all effected characters.

    $ eventTraining.applyEffects()