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
