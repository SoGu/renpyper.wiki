# Tutorial
This page shows how a basic renpyper game can be created.

If you want more detailed information about renpyper, check out our terrific [[Documentation|Documentation]]

## Should I use renpyper?
renpyper is a small framework for Ren'Py and builds upon that. If you don't make a game with Ren'Py, then renpyper is not for you.

If you want to tell a story that is based on the personality model of your characters, then renpyper might be just the thing for you.

Using renpyper adds quite a lot of overhead to your project. So if you seek to make a small and easy game without a lot of effort, then renpyper is probably not the right thing to use.

## How do I install renpyper?
You don't.

In order to use renpyper, you have to do two things:
First download renpyper to your computer. Then copy the directories `characters`, `events` and `persmodel` as well as the file `init_renpyper.rpy` into your Ren'Py project folder. This folder looks something like `renpy-6.99.12.1-sdk\your_project\game`.

In the future (starting with the release of renpyper 0.1), there will be downloads outside of GitHub that only contain the exact files that are used for writing games.

Then, add the line `call renpyper_init` directly after your `start` label in your existing Ren'Py project:

    label start:
	    call renpyper_init
		
And that's it. Now you can use renpyper.

## The general renpyper workflow
Now we can start writing a game.

In general you start off by defining a personality model. You have to define traits, abilities, properties etc.

Then you define your characters by defining their personal traits, abilities etc.

And then you can already start to write your story. This story you can write depending on your character's personality (e.g. an angrier character might be unfriendly and not give your player a quest item). And the story should also change your characters by changing their personality.

If you want to use a more complex event system, you can also do this, although this is only recommended for bigger projects.


## The personality model
The first thing to do is think about the personality model. We have different entities that we can use here. Let's say, we are making a small game about a football team. We could need a few traits for this like: friendlyness, teamworker, determination, patience. Let's stick with those four, because more traits means a more complex game. Of course you can have as many traits as you want.

First we have to define those traits. Because we want all our characters to have those traits, we define them *globally*:

    python:
        global_traits['friendlyness'] = RenpyperTrait(top = 100, bottom = 0)
        global_traits['teamworker'] = RenpyperTrait(top = 100, bottom = 0)
        global_traits['determination'] = RenpyperTrait(top = 100, bottom = 0)
        global_traits['patience'] = RenpyperTrait(top = 100, bottom = 0)

Okay, so now let's say that our characters are defined by their nickname. Let's use a RenpyperProperty for that.

    python:
	    global_properties['nickname'] = RenpyperProperty()
		
And of course we will need the fitness level. A RenpyperMood may be best suited for this, although you could also use a RenpyperTrait.

    python:
	    global_moods['fitness'] = RenpyperMood(top = 1000, bottom = 0)
		
Because we write about a football team, we have to know how well they play football, of course.

    python:
	    global_abilities['football'] = RenpyperAbility(top = 100, bottom = 0)
		
## The Characters
Now that we have established a (very simple) personality model, we can define our characters. For this, we use RenpyperCharacter objects. Here, we do not need to put the characters into a global list, because renpyper does this automatically.

    python:
        lionel = RenpyperCharacter(name = 'Lionel', col = "#0044ff")
        christiano = RenpyperCharacter(name = 'Christiano', col = "#99ff55")
        xavi = RenpyperCharacter(name = 'Xavi', col = "#dedbef")
		
You can build a lot more characters like this.

Now we have to give those characters their personality. We have to "initialize" them. All the characters automatically got all the personality aspects that we have defined earlier.

    python:
        lionel.setTrait('friendlyness', 88)
        lionel.setTrait('teamworker', 91)
        lionel.setTrait('determination', 76)
        lionel.setTrait('patience', 63)
		
        lionel.setProperty('nickname', 'La Pulga')
		
        lionel.setMood('fitness', 795)
		
        lionel.setTalent('football', 1.4) # determines how fast lionel learns football skills,  belongs to the ability
        lionel.setAbility('football', 92)
		
Now just do this for all characters and you are ready to go. From here on it's all about the game.

## Writing your game
Now comes the hard part: actually writing a good game.

You will have to write a lot more text than the reader will see in the end, but this is always the case when branching a story strongly. Basing your story on a personality model makes the branching you have to do quite extreme.

If your main character talks to a teammate, his answer may be dependent on his friendlyness trait. This could look like this:

    if christiano.getTrait('friendlyness') > 80:
        christiano "Well, I don't think this was your best game, but especially in the second half you had some really good moments."
        else if christiano.getTrait('friendlyness') > 40:
            christiano "Hmm, I'm a bit upset. You should really play better next time."
        else:
            christiano "You bastard. That game was crap. I hope the coach won't let you play next time."
		
And on the other hand, the story should change your characters, especially in regards to the player's decisions. This could look like:

    coach "Today is an endurance session. Run 50 laps around the pit."
    menu:
        "How hard should I run, I wonder."
		
        "Give it everything.":
            player.learn('football', 1)
            player.incTrait('determination', 1)
            player.incMood('fitness', -100)
        "Take it easy and talk to the others while running.":
            lionel.incTrait('friendlyness', 1)
            christiano.incTrait('friendlyness', 1)
            xavi.incTrait('friendlyness', 1)
            player.incMood('fitness', -30)
			
If a game lasts long enough, a player can experience completely different game every time she plays.

## Where to go from there?
This tutorial only covered the most basic features of renpyper. renpyper can do a lot more. It has an event system that allows you to write events that don't care about which characters interact in this event. You can give your characters goals that they will try to pursue. You can find more about that in our awesome [[Documentation|Documentation]].

## The future
renpyper is far from finished. In fact, it is still in early stages of development. You may encounter bugs or unpolished parts of the API. If you find a bug, please use the GitHub issue tracker to post it so I can look into that problem.

If you want small features that are just not implemented yet, you can also use the issue tracker.

If you have bigger suggestions, write me a message and we can talk about that.

And finally, if you want to help with development, just get in touch. Most of the time it's like `SoGu.getFlag('does bite')` returns `False`.