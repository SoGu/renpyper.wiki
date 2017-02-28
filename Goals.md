# Goals
This page describes the API of the RenpyperGoal object in detail.

A goal something a character wants to achieve by himself. This can range from something simple as getting a good night's sleep up to optaining world domination. If you want to use goals, you have to build your renpyper game with a strong focus on RenpyperEvents.

Using goals you can let your characters determine themselves what they should do next, e.g. they choose their next event themselves. This can be used to simulate your game world more thoroughly, especially with your NPC, but you could also let your main character pursue their goals themselves - at least every now and then.

## Creating a goal
To create a goal, you have to first specify if this goal has been reached yet. This is done by providing a "reached-function". This function takes a character name as parameter and checks if the goal has been reached. It has to return `True` if the goal is reached and `False` otherwise. For example:

    python:
        def sleepGoalReached(character):
            if global_characters[character].mood('Tiredness') < 200:
                return True
            else:
                return False

Then, you have to create the goal object:

    $ getGoodSleep = RenpyperGoal(reached = sleepGoalReached, name = 'Sleep well')

Parameters:
- `reached` (required): Is the "reached-function".
- `persistent` (optional, `True` by default): boolean. Not implemented yet.
- `name` (optional): string. Is the name of the goal.

### Building up a goal
A goal itself does nothing. In order to be useful, a character has to know what to do when she wants to pursue a goal. Therefore, a goal contains events that help advancing that goal, and subgoals, that can also contain events and further subgoals.

Not every event or subgoal has the same effectiveness for achieving a goal, so there is also an effectiveness parameter.

    $ getGoodSleep.addEvent([sleepEvent, 100])

Parameters:
- `addEvent()` takes exactly one parameter: A python list consisting of exactly two elements. The first one is the event to be added, the second one is its effectiveness. A higher value means it is more effective than another event with a lower value which results in this event to be taken more often by the character.

Adding a goal works almost the same way. First, you build up that subgoal like you would do it with any other goal, then you add it to this goal:

    $ getGoodSleep.addGoal([makeSleepingSituationBetterGoal, 3])

Parameters:
- `addGoal()` takes exactly one parameter: A python list consisting of exactly two elements. The first one is the goal to be added, the second one is its effectiveness.

The effectiveness values of goals and events **do** compete with each other. This means, that the sleepEvent will be pursued much more often in the above example than the makeSleepingSituationBetterGoal.

## Adding a Goal to a Character
Other than most other personality entities like Traits of Properties, Goals are **not** added to a RenpyperCharacter object automatically as it would not make much sense to give every character the same goals.

To add a goal to a character, call `addGoal`.

    $ monty.addGoal(learnPianoGoal, name = 'learn piano')

Parameters:
- `goal` (required): RenpyperGoal object. This is the goal to add to the character.
- `name` (required): string. This is the name by which the goal is stored in the character object.

### Getting the goal object
If you want to interact with a goal object stored in a RenpyperCharacter object, use `goal()`, where the parameter is the name that you have passed the `addGoal` function before:

    $ someGoal = monty.goal('learn piano')

## Pursuing a goal
You can ask a character to pursue a goal. To do this, call the `pursue()` function.

    $ nextEvent = monty.goal('learn piano').pursue(strength = 0.9)

This function returns a RenpyperEvent object. This event can be considered to be the event the character wants to do next.

Parameters:
- `strength` (optional, 0.5 by default): Value between 0.0 and 1.0. If this value is 0.0, then the character chooses between events and subgoals completely on random, if it is 1.0 she always chooses the one with the highest effectiveness. Thus, this value can be considered as "fixity of purpose" for that character. A smart way of using it could be something like:

    $ nextEvent = monty.goal('learn piano').pursue(monty.getTrait('single-mindedness'))

### A character pursuing any goal
To ask a character to pursue any of her goals is not implemented yet (but this feature is planned). This can be circumvented at the moment by giving a character just one goal: her personal goal collection.