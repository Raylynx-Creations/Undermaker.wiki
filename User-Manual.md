# Introduction

In this manual you will find all the necessary information about how to handle Undermaker to:
- Create the game menu.
- Overworld rooms.
- Events in overworld.
- NPC interactions.
- Create battles.
- The available functions to do various stuff
- And more!

Each feature will be explained in detail in its corresponding page, this manual serves as a reference to access them all so you know what this engine is capable of by default and where to find them.

If a specific feature that you're looking for is not found in this manual, most likely the engine doesn't support it, you will have to edit the source code of it to implement the features that you want to add into your Undertale fangame, more information on how to do that is in the [Programmer Manual page](https://github.com/Cezar-Andrade/Undermaker/wiki/Programmer-Manual).

As a user on the engine you will mainly only work with the <ins>**Custom Stuff**</ins> section found in the <ins>**Scripts**</ins> group in the resource tree of Game Maker Studio 2 of the Undermaker engine.

<img width="287" height="299" alt="image" src="https://github.com/user-attachments/assets/c60c5374-6736-422a-87f9-ff697b1b49c9" />

You will also be working a little bit with *some of the objects*, mainly to know what properties they have and what is configurable in them to do various stuff.

<img width="287" height="519" alt="image" src="https://github.com/user-attachments/assets/04097260-31a2-4744-82cd-51eb428d3d15" />

The only reason you will be touching the object would be to make inheritance off of them, so you can have a preconfigured object that you need it for something in specific, more will be explained in the [Objects section](#objects).

> [!NOTE]
> If at any point in the game the player's HP reaches 0, you die and a Game Over sequence plays out, no matter where you are, if in the middle of a dialog or not, battle or not, you die, keep that in mind when handling the player's health.

# Resources

## Objects

Objects are the core of any Game Maker Studio 2 project, without them there's no game, these are the main sources where the code is executed and interactions happen, understanding their purpose and use is important in the making of your own Undertale fangames.

<img width="286" height="495" alt="image" src="https://github.com/user-attachments/assets/fe3d1f02-5269-4eab-82b0-cae26e4595b8" />

A list of objects will be given which you can click on and see more information about them, what properties they contain and how you can use them in the Undermaker engine.

Of all the objects in the Undermaker engine, the ones you should worry about the most are:
- [obj_collision]()
- [obj_entity]()
- [obj_interaction]()
- [obj_spawn_point]()
- [obj_trigger]()
- [obj_renderer]()
- [obj_player_overworld]()
As these are the generic objects that will give shape to everything in the **overworld rooms** (obj_renderer specially works in battles too).

In battles the objects:
- [obj_battle_bullet]()
- [obj_battle_platform]()
- [obj_battle_box]()
- [obj_battle_button]()
- [obj_player_battle]()
Are the ones that do a lot of interactions when the player is doging an enemy attack, even the buttons have their own way of interacting.

The rest of the objects are just childs of the other objects with their predefined properties, except obj_game, ***DO NOT TOUCH OBJ_GAME UNDER ANY CIRCUMSTANCE IF YOU DON'T KNOW WHAT YOU'RE DOING***, obj_game is the core of the Undermaker engine, the one that coordinates all events in game menus, overworld and battles.

## Scripts

Scripts are the place where code is stored in functions or constructors to do diverse actions in the engine, separated in two sections, the <ins>Custom Stuff</ins> section is the one you will manage, for more advanced stuff and modifying the engine see the [Programmer Manual page](https://github.com/Cezar-Andrade/Undermaker/wiki/Programmer-Manual) as you will be interacting with the <ins>Engine</ins> section to know the ins and outs of the Undermaker engine.

<img width="282" height="513" alt="image" src="https://github.com/user-attachments/assets/3826e1b2-d9aa-413d-90c6-150aaf066c32" />

A brief explanation and detail on what the scripts contain and how you should use them is detailed in their corresponding section, just click on the script page you want to know more about.

Battle scripts:
- [scr_battle_backgrounds]()
- [scr_random_encounter]()
- [scr_enemies]()
- [scr_enemie_attacks]()
- [scr_enemie_bullets]()
- [scr_menu_attacks]()
- [scr_flee_events]()
- [scr_player_attacks]()

Overworld scripts:
- [scr_cell_functions]()

Util scripts (Scripts that are useful anywhere on the game, overworld or battle):
- [scr_custom_dialog_functions]()
- [scr_item_functions]()

General scripts (Settings, data of the game and helper functions):
- [scr_game_constants]()
- [scr_game_menu]()
- [scr_game_settings]()
- [scr_get_texts_functions]()
- [scr_initial_save_file_data]()
- [scr_room_border_ids]()
- [scr_room_music_ids]()

## Functions

Functions although not part of fancy objects that you can drag and drop on rooms or nice looking visuals are the source of important features the engine can trigger like events, battle sequences, random encounter settings and much more.

<img width="769" height="417" alt="image" src="https://github.com/user-attachments/assets/62ebf0bd-f279-4bdb-900e-b585b7853888" />

There's a lot of functions used in different parts of the game, some of them only work on battles, others on overworld and others anywhere and change the settings of the game or trigger stuff.

> [!CAUTION]
> It is important that you avoid executing functions where they are not meant to be executed, keep overworld functions only when the player is on an overworld room and battle functions only when the player is in battle, not doing so will cause errors, crashes or worse.

A list of all functions and their intended way of usage can be found in the [User Functions page]()

# Engine Parts

> [!WARNING]
> Before starting, it is important that in the **very first room the game starts on**, you place the <ins>obj_game</ins>, otherwise the engine will not function properly, the engine runs heavily its logic on that object, it's the core of it besides the several scripts's functions it relies on.

## Game Configuration and Settings (Recommended first thing you do)

These are constants and variables that you define to setup the game's initial settings, game window size in which resolution will be calculated, and more settings that define some aspects of the game.

<img width="420" height="289" alt="image" src="https://github.com/user-attachments/assets/d856da18-066c-4184-9454-a43d6c3a8d52" />

> [!NOTE]
> While the settings and configurations may not be many, it is important to name what they do and how these impact the game in their own section.

[Game configuration and settings]()

## Game Menu (Recommended second thing you do when creating your game)

Every game needs a menu, mainly so you can configure settings like fullscreen, size of window, volumes, borders, etc.

<img width="974" height="584" alt="image" src="https://github.com/user-attachments/assets/843d3344-8908-4f13-8ec3-7dbfd68c22ce" />

Making a game menu for your fangame is essential, as it's the first thing players will see in your game and the one that will lead you towards the game itself, learn how to make a simple menu with all the necessary settings for your users to have the best experience in whatever fangame you create.

If you don't want to make a menu yet, you have to at least make a simple one so you can access the game and test out stuff that you want to see in your game, or check out how to test your rooms and game without a game menu once you have learned how to make a game menu!

You will be working mainly in the script <ins>scr_game_menu</ins> for all the stuff that can be done with a game menu.

1. [Learning the basics of how to make a game menu]()
2. [Making a simple game menu]()
3. [Setting up submenus for settings or more]()
4. [Making an achievement menu system]()
5. [Testing rooms without a game menu (Skipping the game menu)]()

## Overworld and Player in the Overworld

The overworld is the part players traverse, interact and play with the world you craft, with several interactions, and triggers to various events that flesh out and shape the story you want to tell.

<img width="614" height="453" alt="image" src="https://github.com/user-attachments/assets/c33ceea1-4c1a-4758-b486-d022ee5abca9" />

The overworld is mostly object oriented, so it is recommended you understand the properties and usages of the overworld objects in the [Objects section](#objects).

> [!TIP]
> Before proceeding, it is recommended you have finished the [Game Menu section](#game-menu) as the game menu sends you to the overworld usually, so you understand the flow of the game.

> [!WARNING]
> In the overworld there has to be always an <ins>obj_player_overworld</ins> present, even in battles too (although is invisible there), mostly because most interactions and events depend on the player, so make sure the player is always present and never removed, if you need the player removed and such, set its alpha to 0 and make it not collidable.

1. [Learning the basics of overworld rooms]()
2. [Properties of the player object]()
3. [Managing interactions in objects (pushing, state manipulation, moving)]()
4. [Room transitions]()
5. [Event management and triggering]()
6. [Music and dynamic borders in overworld]()

### Cell Functions (Player Menu)

Whenever the player is in their menu, they can see their stats, items in the inventory and use their cellphone to do actions like calling other characters or accessing dimentional boxes, but it could be something more.

<img width="466" height="268" alt="image" src="https://github.com/user-attachments/assets/ca136479-45fc-4a2b-95b2-0c5da1a3afd8" />

So the Cell functions are just functions that execute when the player selects the CELL and selects an option of many, they are found in the <ins>scr_cell_functions</ins>.

> [!IMPORTANT]
> The CELL options's UI text is located in the <ins>UI texts <language>.json</ins> file as the system requires it so, make sure you use those as well as using the dialogues from the <ins>Dialogues <language>.json</ins> file for translation purposes.

1. [Setting up the CELL options]()
2. [Executing functions/events from CELL options]()

## Dialogues system

The dialogues system is an entire separate thing that doesn't depend on Overworld or Battle scenarios, you can trigger a dialog anywhere anytime on the game, to say stuff and whatnot.

<img width="427" height="151" alt="image" src="https://github.com/user-attachments/assets/ec19b3de-bf07-4209-ab00-3136820df2ef" />
<img width="478" height="334" alt="image" src="https://github.com/user-attachments/assets/3b4bced1-35b2-46ad-a22e-48c60ac85857" />

> [!IMPORTANT]
> This is not really mandatory but it is recommended that for any dialogues you use in the game, you **fetch them from the <ins>Dialogues <language> text file</ins>** which should contain all the dialogues you will use in your game, this is so you can easily translate stuff in your game later on without having dialog scattered around the code in several parts of your code.

To create different dialogues and trigger different events while a dialog is playing, as well as other features the dialog system has included in them, dialogues use a variety of <ins>commands</ins> enclosed in **squared brackets []** with specific words and data in them to make the text have different effects and trigger other functions of the game.

1. [How to create dialog instances anywhere in the game]()
2. [Commands of the dialog system]()
3. [Usage and manipulation of the dialog system through its exposed functions]()

> [!NOTE]
> The dialogues used in the whole engine use this system, so anywhere where you the engine asks for a dialogue, you can use the commands and dialog functions as long as you use the correct **reference of the dialog system**, which is the <ins>obj_game.dialog</ins> variable.

## Items

Items are also an important part of Undertale, giving you stats as equippable armor and weapons as well as mainly healing up the HP you lose in battles or other events.

<img width="451" height="351" alt="image" src="https://github.com/user-attachments/assets/016ab5fc-81b4-4ac1-bf80-8b721316afa8" />   <img width="449" height="312" alt="image" src="https://github.com/user-attachments/assets/e7d88c17-b8e7-4b40-ae21-dd61e12f39b0" />

> [!CAUTION]
> It is mandatory that for any dialogues, item name, info and more you use in your items, you **add them in the <ins>Item pool <language> text file</ins>** which should contain all the text you will use for your items, this is so you can easily translate stuff in your game later on without having dialog scattered around the code in several parts of your code and also because the engine demands it's there.

Mainly you will edit the script <ins>scr_item_functions</ins> where you will be modifying the existing code to make diverse behaviors on your items that you define and the language text file named <ins>Item pool <language>.json</ins>.

1. [Learning the basic of item properties and creation]()
2. [Defining item dialogues and types]()
3. [Triggering events with items]()

## Saving Progress and Data



## Language Text Files



## Battles

Battles are the main mechanic of mostly all RPGs, Undertale is not an exception, battles in Undertale are more complex than the normal RPG ones tho, so let's take a dive in and see how to handle the different parts of the battle!

<img width="627" height="472" alt="image" src="https://github.com/user-attachments/assets/a739964e-90fa-48f0-8e42-09cc068216be" />

Battles have various moving parts happening all at once and some in specific moments, it's quite an extensive topic to cover, so it will be covered in their corresponding subsections.

> [!NOTE]
> There are two types of battles that you can start/create, the main battles which contains enemies and turn based combat, requiring defining all parts of a battle, and the one where the player just dodges one single attack and then goes back to the overworld, which require at least one enemy attack to be defined and optionally a background.

Battles in general follow this cycle:
1. A battle is triggered to start (either with enemies or just an attack to dodge).
2. An animation plays out and you enter tha battle room/interface.
3. If it's just an attack you dodge and go back to the overworld, otherwise you stay and get a turn to select your action in the buttons (unless the state is changed with an initial function that executes when triggering the battle).
4. You take your turn performing an action (either ACTing, FIGHTing, FLEEing, etc.)
5. An event corresponding to the action you perform executes and may involve a mini game, dialog or animation to trigger.
6. Your turn ends, the enemy gets to say a dialog, if none then the enemy's (or enemies's) attack starts.
7. You dodge and the attack finishes, if the enemy has a dialog it says it and you get your turn back, if not it goes to your turn immediatelly.
8. If an enemy has a menu attack defined, it triggers it and you are dodging a menu attack while it's your turn now and since it's your turn again the cycle repeats!
9. The battle cycles through the steps 4 to 8 until either the player dies, flees or the enemies are defeated (by killing them or sparing them), if you're alive you get rewards depending on how many and how you defeated the enemies and go back to the overworld.

This cycle implies many features that you can configure like the <ins>mini games used for the player attacking</ins> a monster, the <ins>dialog result from ACTing</ins> with an enemy, when the <ins>player attempts to FLEE playing an animation</ins> succeding or not, the <ins>attacks of the enemies</ins>, flavour text, etc.

It's a lot to cover, more than the overworld, but nonetheless the core of Undertale fangames, every single one of these aspects will be covered in this section, so keep reading!

### Enemies

There cannot be battles without enemies! Here you will learn how to use the functions and properties of enemies to create diverse enemies, select their dialogues, flavour texts and attacks they select for players to dodge.

<img width="477" height="302" alt="image" src="https://github.com/user-attachments/assets/53070971-091c-41cb-8018-9b5a8ffaccda" />   <img width="533" height="312" alt="image" src="https://github.com/user-attachments/assets/a2c5c7ae-96af-43fb-bd82-b1d94f06bd5d" />

You will be working mainly with the script <ins>scr_enemies</ins> for all your enemy creation stuff, other scripts manage specific parts of enemies like the attacks and bullets they use, but that's covered in the [Enemy Attacks and Bullets section](#enemy-attacks-and-bullets).

1. [Learning the basics of enemy properties]()
2. [Position and animation of enemies]()
3. [Flavor text dialog flow control and manipulation]()
4. [Dialog and Attack selection of enemies]()
5. [ACT commands on enemies]()

### Enemy Attacks and Bullets (Menu Attacks too)



### Player Attacks (FIGHT)



### Player Flee Events (MERCY - FLEE)



### Battle Backgrounds



### Random Encounters (Battle Triggering)

While not necessary for you to setup (in case you want to make a full on somewhat of a story telling story without battles or visual novel), you can define specific settings and options to make random encounters, specifying a specific combination of enemies, some specific combination of enemies that cannot appear, number of steps to trigger, maximum number of enemies, minimum number of them, etc.

<img width="205" height="181" alt="image" src="https://github.com/user-attachments/assets/2cd233be-96f6-436c-b5a4-2495726ef141" />

> [!TIP]
> It is recommended you have a solid understanding on how Enemies are created and managed as well as Battle Backgrounds since we need enemies to trigger a random battle encounter and a background to give it more life (although background is not mandatory), if you're triggering a battle sequence to just dodge one single attack, then you don't necessarilly need enemies, but you do need an <ins>Enemy Attack</ins> at least.

1. [Configuring and setting up the random encounters]()
2. [Triggering battles without the random encounter system]()
3. [Triggering attack only battles in events]()