# Introduction

In this manual you will find all the necessary information about how to handle Undermaker to:
- Create the game menu.
- Create battles.
- Overworld rooms.
- Events in overworld.
- NPC interactions.
- The available functions to do various stuff
- And more!

Each feature will be explained in detail in its corresponding page, this manual serves as a reference to access them all so you know what this engine is capable of by default and where to find them.

If a specific feature that you're looking for is not found in this manual, most likely the engine doesn't support it, you will have to edit the source code of it to implement the features that you want to add into your Undertale fangame, more information on how to do that is in the [Programmer Manual page](https://github.com/Cezar-Andrade/Undermaker/wiki/Programmer-Manual).

As a user on the engine you will mainly only work with the <ins>**Custom Stuff**</ins> section found in the <ins>**Scripts**</ins> group in the resource tree of Game Maker Studio 2 of the Undermaker engine.

<img width="287" height="299" alt="image" src="https://github.com/user-attachments/assets/c60c5374-6736-422a-87f9-ff697b1b49c9" />

You will also be working a little bit with *some of the objects*, mainly to know what properties they have and what is configurable in them to do various stuff.

<img width="287" height="519" alt="image" src="https://github.com/user-attachments/assets/04097260-31a2-4744-82cd-51eb428d3d15" />

The only reason you will be touching the object would be to make inheritance off of them, so you can have a preconfigured object that you need it for something in specific, more will be explained in the [Objects section](#objects).

# Resources

## Objects

Objects are the core of any Game Maker Studio 2 project, without them there's no game, these are the main sources where the code is executed and interactions happen, understanding their purpose and use is important in the making of your own Undertale fangames.

<img width="286" height="495" alt="image" src="https://github.com/user-attachments/assets/fe3d1f02-5269-4eab-82b0-cae26e4595b8" />

A list of objects will be given which you can click on and see more information about them, what properties they contain and how you can use them in the Undermaker engine.

Of all the objects in the Undermaker engine, the ones you should worry about the most are:
- obj_collision
- obj_entity
- obj_interaction
- obj_spawn_point
- obj_trigger
- obj_renderer
- obj_player_overworld
As these are the generic objects that will give shape to everything in the overworld rooms (obj_renderer specially works in battles too).

In battles the objects:
- obj_battle_bullet
- obj_battle_platform
- obj_battle_box
- obj_battle_button
- obj_player_battle
Are the ones that do a lot of interactions when the player is doging an enemy attack, even the buttons have their own way of interacting.

The rest of the objects are just childs of the other objects with their predefined properties, except obj_game, ***DO NOT TOUCH OBJ_GAME UNDER ANY CIRCUMSTANCE IF YOU DON'T KNOW WHAT YOU'RE DOING***, obj_game is the core of the Undermaker engine, the one that coordinates all events in game menus, overworld and battles.

## Scripts

Scripts are the place where code is stored in functions or constructors to do diverse actions in the engine, separated in two sections, the <ins>Custom Stuff</ins> section is the one you will manage, for more advanced stuff and modifying the engine see the [Programmer Manual page](https://github.com/Cezar-Andrade/Undermaker/wiki/Programmer-Manual) as you will be interacting with the <ins>Engine</ins> section to know the ins and outs of the Undermaker engine.

<img width="282" height="513" alt="image" src="https://github.com/user-attachments/assets/3826e1b2-d9aa-413d-90c6-150aaf066c32" />

A brief explanation and detail on what the scripts contain and how you should use them is detailed in their corresponding section, just click on the script page you want to know about.

- [list all scripts, soon x3]

## Functions

Functions although not part of fancy objects that you can drag and drop on rooms or nice looking visuals are the source of important features the engine can trigger like events, battle sequences, random encounter settings and much more.

<img width="769" height="417" alt="image" src="https://github.com/user-attachments/assets/62ebf0bd-f279-4bdb-900e-b585b7853888" />

There's a lot of functions used in different parts of the game, some of them only work on battles, others on overworld and others anywhere and change the settings of the game or trigger stuff.

> [!IMPORTANT]
> It is important that you avoid executing functions where they are not meant to be executed, keep overworld functions only when the player is on an overworld room and battle functions only when the player is in battle, not doing so will cause errors, crashes or worse.

A list of all functions and their intended way of usage can be found in the [User Functions page]()

# Engine Parts

## Game Menu (Recommended first thing you do)

Every game needs a menu, mainly so you can configure settings like fullscreen, size of window, volumes, borders, etc.

<img width="974" height="584" alt="image" src="https://github.com/user-attachments/assets/843d3344-8908-4f13-8ec3-7dbfd68c22ce" />

Making a game menu for your fangame is essential, as it's the first thing players will see in your game and the one that will lead you towards the game itself, learn how to make a simple menu with all the necessary settings for your users to have the best experience in whatever fangame you create.

If you don't want to make a menu yet, you have to at least make a simple one so you can access the game and test out stuff that you want to see in your game.

1. [Learning the basics of how to make a game menu]()
2. [Making a simple game menu]()
3. [Setting up submenus for settings or more]()
4. [Making an achievement menu system]()

## Overworld Management

To be continued...