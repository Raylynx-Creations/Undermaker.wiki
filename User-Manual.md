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

If a specific feature that you're looking for is not found in this manual, most likely the engine doesn't support it, you will have to edit the source code of it to implement the features that you want to add into your Undertale fangame, more information on how to do that is in the [Programmer Manual page](https://github.com/Raylynx-Creations/Undermaker/wiki/Programmer-Manual).

As a user on the engine you will mainly only work with the <ins>**Custom Stuff**</ins> section found in the <ins>**Scripts**</ins> group in the resource tree of Game Maker Studio 2 of the Undermaker engine.

<img width="287" height="299" alt="image" src="https://github.com/user-attachments/assets/c60c5374-6736-422a-87f9-ff697b1b49c9" />

You will also be working a little bit with *some of the objects*, mainly to know what properties they have and what is configurable in them to do various stuff.

<img width="287" height="519" alt="image" src="https://github.com/user-attachments/assets/04097260-31a2-4744-82cd-51eb428d3d15" />

The only reason you'd change the objects would be to make inheritance off of them, so that you can use it as a preconfigured preset of an object that you can change for your specific needs, more of that will be explained in the [Objects section](#objects).

> [!NOTE]
> If at any point in the game the player's HP reaches 0, you die and a Game Over sequence plays out, no matter where you are, if in the middle of a dialog or not, battle or not, you die, keep that in mind when handling the player's health.

# Resources

## Objects

Objects are the core of any Game Maker Studio 2 project, without them there's no game, these are the main sources where the code is executed and interactions happen, understanding their purpose and use is important in the making of your own Undertale fangames.

<img width="286" height="495" alt="image" src="https://github.com/user-attachments/assets/fe3d1f02-5269-4eab-82b0-cae26e4595b8" />

You'll be mainly using these objects in the Undermaker Engine, the ones you need to worry about the most are:
- [obj_collision](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Objects#obj_collision---collision-object)
- [obj_entity](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Objects#obj_entity---entity-object)
- [obj_interaction](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Objects#obj_interaction---interaction-object)
- [obj_spawn_point](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Objects#obj_spawn_point---spawn-point-object)
- [obj_trigger](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Objects#obj_trigger---trigger-object)
- [obj_renderer](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Objects#obj_renderer---auxiliar-renderer-object)
- [obj_player_overworld](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Objects#obj_player_overworld---player-object)

As these are the generic objects that will give shape to everything in the **overworld rooms** (`obj_renderer` specially works in battles too).

Children from the `obj_entity`, these object provide basic funcionality on the overworld rooms:
- [obj_item_box](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual%3A-Objects#obj_item_box---item-box-object)
- [obj_save_point](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual%3A-Objects#obj_save_point---save-point-object)

In battles the objects:
- [obj_battle_bullet](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Objects#obj_battle_bullet---bullet-object)
- [obj_battle_platform](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Objects#obj_battle_platform---platform-object)
- [obj_battle_box](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Objects#obj_battle_box---boxarena-object)
- [obj_battle_button](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Objects#obj_battle_button---button-object)
- [obj_player_battle](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Objects#obj_player_battle---players-soul-object)

Are the ones that do a lot of interactions when the player is doging an enemy attack, even the buttons have their own way of interacting.

***DO NOT TOUCH `obj_game` UNDER ANY CIRCUMSTANCE IF YOU DON'T KNOW WHAT YOU'RE DOING***, `obj_game` is the core of the Undermaker engine, the one that coordinates all events in game menus, overworld and battles.

## Scripts

Scripts are the place to make helper functions and/or constructors, these doing diverse actions throughout the engine, separated in two sections, the <ins>Custom Stuff</ins> section is the one you will manage, for more advanced stuff and modifying the engine see the [Programmer Manual page](https://github.com/Raylynx-Creations/Undermaker/wiki/Programmer-Manual) as you will be interacting with the <ins>Engine</ins> section to know the ins and outs of the Undermaker engine.

<img width="266" height="517" alt="image" src="https://github.com/user-attachments/assets/32f59162-8e28-4d85-b633-ff80e40e4c43" />

A brief explanation and detail on what the scripts contain and how you should use them is detailed in their corresponding section, just click on the script page you want to know more about.

Battle scripts:
- [scr_battle_backgrounds](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Scripts#scr_battle_backgrounds---battle-backgrounds)
- [scr_random_encounter](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Scripts#scr_random_encounter---random-encounter-functions)
- [scr_enemies](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Scripts#scr_enemies---enemies)
- [scr_enemie_attacks](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Scripts#scr_enemie_attacks---enemy-normal-attacks)
- [scr_enemie_bullets](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Scripts#scr_enemie_bullets---enemy-bullet-behaviors)
- [scr_menu_attacks](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Scripts#scr_menu_attacks---enemy-menu-attacks)
- [scr_flee_events](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Scripts#scr_flee_events---flee-events)
- [scr_player_attacks](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Scripts#scr_player_attacks---player-attacks)

Overworld scripts:
- [scr_cell_functions](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Scripts#scr_cell_functions---cell-option-behaviors)

Utility scripts (Scripts that are useful anywhere on the game, overworld or battle):
- [scr_custom_dialog_functions](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Scripts#scr_custom_dialog_functions---custom-user-made-functionsbehaviors)
- [scr_item_functions](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Scripts#scr_item_functions---item-function-behaviors)

General scripts (Settings, data of the game and helper functions):
- [scr_game_constants](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Scripts#scr_game_constants---game-constant-configuration)
- [scr_game_menu](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Scripts#scr_game_menu---game-menu)
- [scr_game_settings](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Scripts#scr_game_settings---game-settings-configuration)
- [scr_get_texts_functions](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Scripts#scr_get_texts_functions---auxiliar-language-text-files-fetching-functions)
- [scr_initial_save_file_data](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Scripts#scr_initial_save_file_data---initial-save-file-configuration)
- [scr_language_texts](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual%3A-Scripts#scr_language_texts---language-translation)
- [scr_room_border_ids](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Scripts#scr_room_border_ids---room-border-definition)
- [scr_room_music_ids](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Scripts#scr_room_music_ids---overworld-room-music-definition)

## Functions

Functions although not part of fancy objects that you can drag and drop on rooms or nice looking visuals, are the source of important features the engine can handle like events, battle sequences, random encounter settings and much more.

<img width="769" height="417" alt="image" src="https://github.com/user-attachments/assets/62ebf0bd-f279-4bdb-900e-b585b7853888" />

There's a lot of functions used in different parts of the game, some of them only work on battles, others on overworld and others anywhere and change the settings of the game or trigger stuff.

> [!CAUTION]
> It is important that you avoid executing functions where they are not meant to be executed, keep overworld functions only when the player is on an overworld room and battle functions only when the player is in battle, not doing so will cause bugs, crashes or worse.

A list of all functions and their intended way of be used can be found in the [User Functions page](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Functions)

# Engine Parts

> [!WARNING]
> Before starting, it is **important that in the very first room the game starts on, you place the `obj_game`**, otherwise the engine will not function properly, the engine runs heavily its logic on that object, it's the core of it besides the several scripts's functions it relies on.

## Game Configuration and Settings (Recommended first thing you do)

These are constants and variables that you define to setup the game's initial settings, game window size in which resolution will be calculated, and more settings that define some aspects of the game.

<img width="420" height="289" alt="image" src="https://github.com/user-attachments/assets/d856da18-066c-4184-9454-a43d6c3a8d52" />

> [!NOTE]
> While the settings and configurations may not be many, it is important to name what they do and how these impact the game.

> [!IMPORTANT]
> In this area you will find some settings corresponding to using different languages in your game, you can find more information about them in the [Languages Script section](#languages-script-and-also-sprites-and-fonts-for-different-languages)

[Game configuration and settings](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Game-configuration-and-settings)

## Game Menu (Recommended second thing you do when creating your game)

Every game needs a game (or main) menu, so that you can change your settings on the get-go, things like fullscreen, window size, volume, borders, etc.

<img width="974" height="584" alt="image" src="https://github.com/user-attachments/assets/843d3344-8908-4f13-8ec3-7dbfd68c22ce" />

Making a game menu for your fangame is essential, as it's the first thing players will see in your game and the one that will lead you towards the game itself, learn how to make a simple menu with all the necessary settings for your users to have the best experience in whatever fangame you create.

If you don't want to make a menu yet, you have to at least make a simple one so you can access the game and test out stuff that you want to see in your game, or check out how to test your rooms and game without a game menu once you have learned how to make a game menu!

You will be working mainly in the script `scr_game_menu` for all the stuff that can be done with a game menu.

1. [Basics of how to make a game menu](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Game-menu#1-basics-of-game-menu-properties)
2. [Making a simple game menu](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Game-menu#2-making-a-simple-game-menu)
3. [Setting up submenus for settings or more](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Game-menu#3-setting-up-submenus-for-settings-or-more)
4. [Making an achievement menu system](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Game-menu#4-making-an-achievement-menu-system)
5. [Testing rooms without a game menu (Skipping the game menu)](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Game-menu#5-testing-rooms-without-a-game-menu-skipping-the-game-menu)

## Overworld and Player in the Overworld

> [!TIP]
> Before proceeding, it is recommended you have finished the [Game Menu section](#game-menu) as the game menu sends you to the overworld usually, so you understand the flow of the game.

The overworld is the part players traverse, interact and play with the world you craft, with several interactions, and triggers to various events that flesh out and shape the story you want to tell.

<img width="614" height="453" alt="image" src="https://github.com/user-attachments/assets/c33ceea1-4c1a-4758-b486-d022ee5abca9" />

The overworld is mostly object oriented, so it is recommended you understand the properties and usages of the overworld objects in the [Objects section](#objects).

> [!WARNING]
> In the overworld there always has to be an `obj_player_overworld` instance present, even in battles too (although it's invisible there), mostly because most interactions and events depend on the player, so make sure the player is always present and never removed, if you need the player removed and such, set its alpha to 0 and make it not collidable by setting its `can_collide` property to false.

1. [Basics of overworld rooms](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Overworld-and-player-in-the-overworld#1-basics-of-overworld-rooms)
2. [Properties of the player object](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Overworld-and-player-in-the-overworld#2-properties-of-the-player-object)
3. [Managing interactions in objects (pushing, state manipulation, moving)](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Overworld-and-player-in-the-overworld#3-managing-interactions-in-objects-pushing-state-manipulation-moving)
4. [Room transitions](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Overworld-and-player-in-the-overworld#4-room-transitions)
5. [Event management and triggering](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Overworld-and-player-in-the-overworld#5-event-management-and-triggering)
6. [Music and dynamic borders in overworld](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Overworld-and-player-in-the-overworld#6-music-and-dynamic-borders-in-overworld)

### Cell Functions (Player Menu)

Whenever the player is in their menu, they can see their stats, items in the inventory and use their cellphone to do actions like calling other characters or accessing dimentional boxes, but it could be something more.

<img width="466" height="268" alt="image" src="https://github.com/user-attachments/assets/ca136479-45fc-4a2b-95b2-0c5da1a3afd8" />

So the Cell functions are just functions that execute when the player selects the CELL and selects an option of many, they are found in the `scr_cell_functions`.

> [!IMPORTANT]
> The CELL options's UI text is located in the ui text function of the `scr_language_texts` script, the system requires it to be there, make sure you use that as well as using the dialogues function from the same script for your dialogues too for easy on translation.

1. [Setting up the CELL options](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Overworld-‐-Cell-functions-(Player-menu)#1-setting-up-the-cell-options)
2. [Executing functions/events from CELL options](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Overworld-‐-Cell-functions-(Player-menu)#2-executing-functionsevents-from-cell-options)

## Dialogues system

The dialogues system is an entire separate thing that doesn't depend on Overworld or Battle scenarios, you can trigger a dialog anywhere anytime on the game, to say stuff and whatnot.

<img width="427" height="151" alt="image" src="https://github.com/user-attachments/assets/ec19b3de-bf07-4209-ab00-3136820df2ef" />
<img width="478" height="334" alt="image" src="https://github.com/user-attachments/assets/3b4bced1-35b2-46ad-a22e-48c60ac85857" />

> [!IMPORTANT]
> This is not really mandatory but it is recommended that for any dialogues you use in the game, you **fetch them from the dialogues function from the `scr_language_texts` script** which should contain all the dialogues you will use in your game, this is so you can easily translate stuff in your game later on without having dialog scattered around in several parts of your code.

To create different dialogues and trigger different events while a dialog is playing, as well as other features the dialog system has included in them, dialogues use a variety of <ins>commands</ins> enclosed in **squared brackets []** with specific words and data in them to make the text have different effects and trigger other functions of the game.

1. [How to create dialog instances anywhere in the game](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Dialogues-system#1-how-to-create-dialog-instances-anywhere-in-the-game)
2. [Commands of the dialog system](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Dialogues-system#2-commands-of-the-dialog-system)
3. [Usage and manipulation of the dialog system through its exposed functions](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Dialogues-system#3-usage-and-manipulation-of-the-dialog-system-through-its-exposed-functions)

> [!NOTE]
> The dialogues used in the whole engine use this system, so anywhere where you the engine asks for a dialogue, you can use the commands and dialog functions as long as you use the correct **reference of the dialog system**, which is the `obj_game.dialog` variable.

## Items

Items are also an important part of Undertale, giving you stats as equippable armor and weapons as well as mainly healing up the HP you lose through battles or other events.

<img width="451" height="351" alt="image" src="https://github.com/user-attachments/assets/016ab5fc-81b4-4ac1-bf80-8b721316afa8" />   <img width="449" height="312" alt="image" src="https://github.com/user-attachments/assets/e7d88c17-b8e7-4b40-ae21-dd61e12f39b0" />

> [!CAUTION]
> It is mandatory that for any dialogues, item name, info and more you use in your items, you **add them in the item pool function of the `scr_language_texts` script** which should contain all the text you will use for your items, this is so you can easily translate stuff in your game later on without having dialog scattered around in several parts of your code and also because the engine demands it there.

You'll mainly change the script `scr_item_functions`, changing existing code to customize the behavior for the items that you define in the item pool function from the `scr_language_texts` script.

1. [Basics of item properties and creation](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Items#1-basics-of-item-properties-and-creation)
2. [Defining item dialogues and types](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Items#2-defining-item-dialogues-and-types)
3. [Triggering events with items](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Items#3-triggering-events-with-items)

## Saving Progress and Data (Settings)

Progress in games need to have a way to be saved so players can take breaks and come back where they left the game last time, managing and saving said progress correctly and properly is important for any game for that reason.

<img width="413" height="163" alt="image" src="https://github.com/user-attachments/assets/39ff0522-bed8-40be-a863-e8755fa51437" />

Saving data of the game and settings are handled differently with specific functions and objects, including a little interface for the player to select if they want to save and some stats of the game being shown to the player.

> [!NOTE]
> By default the engine itself only handles one save file, there are not multiple save files, if you want to add support to multiple save files, check out the [Programmer Manual page](https://github.com/Cezar-Andrade/Undermaker/wiki/Programmer-Manual) for it.

1. [Saving in-game with save points in overworld](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Saving-progress-and-data-(Settings)#1-saving-in-game-with-save-points-in-overworld)
2. [Saving game settings from the game menu](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Saving-progress-and-data-(Settings)#2-saving-game-settings-from-the-game-menu)

## Languages Script (and also Sprites and Fonts for different Languages)

While not necessary, the Languages Script, Sprites and Fonts for different languages are used in the engine to give an easy way to access text (either written or on the sprites themselves) used in the game for translation purposes, all dialogs, UI texts are packed in functions inside this script so it is not scattered around in the game's code and can easily be translated (or exchanged with other sprites in the case of sprites).

<img width="421" height="366" alt="image" src="https://github.com/user-attachments/assets/4fd5cfa1-d6c6-40cc-88d2-6f063621f836" />

> [!TIP]
> Depending on your target language, the fonts may not support the character the language contains, like japenese or russian, so make sure the fonts you use for specific languages are included in the project's resources, you can assign each font to its corresponding language, you don't have to find a font that supports all characters of your target languages.

1. [Basics of the languages script](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Languages-Script#1-basics-of-the-languages-script)
2. [UI text language function](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Languages-Script#2-ui-text-language-function)
3. [Dialogues and Item language functions](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Languages-Script#3-dialogues-and-item-language-functions)
4. [Setting up Sprites and Fonts for different languages](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Languages-Script#4-setting-up-sprites-and-fonts-for-different-languages)

## Battles

Battles are the main mechanic of most RPGs, Undertale is not an exception, battles in Undertale are more complex than your typical RPG, so let's take a dive in and see how to handle the different parts of the battle!

<img width="627" height="472" alt="image" src="https://github.com/user-attachments/assets/a739964e-90fa-48f0-8e42-09cc068216be" />

Battles have various parts that can move all at once during specific moments, it's quite an extensive topic to cover, so it will be covered in their corresponding subsections.

> [!NOTE]
> There are two types of battles that you can start/create, the main battles which contains enemies and turn based combat, requiring defining all parts of a battle, and the one where the player just dodges one single attack and then goes back to the overworld, which require at least one enemy attack to be defined and optionally a background.

Battles in general follow this cycle:
1. A battle is triggered to start (either with enemies or just an attack to dodge).
2. An animation plays out and you enter the battle room/interface.
3. If it's just an attack you dodge and go back to the overworld, otherwise you stay and get a turn to select your action in the buttons (unless the state is changed with an initial function that executes when triggering the battle).
4. You take your turn performing an action (either ACTing, FIGHTing, FLEEing, etc.)
5. An event corresponding to the action you perform executes and may involve a minigame, dialog or animation to trigger.
6. Your turn ends, the enemy gets to say a dialog, if none then the enemy's or enemies' attack starts.
7. You dodge and the attack finishes, if the enemy has a dialog it says it and you get your turn back, if not it goes to your turn immediatelly.
8. If an enemy has a menu attack defined, it triggers it and you are dodging a menu attack while it's your turn now and since it's your turn again the cycle repeats!
9. The battle cycles through the steps 4 to 8 until either the player dies, flees or the enemies are defeated (by killing them or sparing them), if you're alive you get rewards depending on how many and how you defeated the enemies and go back to the overworld.

This cycle implies many features that you can configure like the <ins>minigames used for the player attacking</ins> a monster, the <ins>dialog result from ACTing</ins> with an enemy, when the <ins>player attempts to FLEE playing an animation</ins> succeding or not, the <ins>attacks of the enemies</ins>, flavor text, etc.

It's a lot to cover, more than the overworld, but nonetheless the core of Undertale fangames, every single one of these aspects will be covered in this section, so keep reading!

### Enemies

There cannot be battles without enemies! Here you will learn how to use the functions and properties of enemies to create diverse enemies, select their dialogues, flavour texts and attacks they select for players to dodge.

<img width="477" height="302" alt="image" src="https://github.com/user-attachments/assets/53070971-091c-41cb-8018-9b5a8ffaccda" />   <img width="533" height="312" alt="image" src="https://github.com/user-attachments/assets/a2c5c7ae-96af-43fb-bd82-b1d94f06bd5d" />

You will be working mainly with the script <ins>scr_enemies</ins> for all your enemy creation stuff, other scripts manage specific parts of enemies like the attacks and bullets they use, but that's covered in the [Enemy Attacks and Bullets section](#enemy-attacks-and-bullets-menu-attacks-too).

1. [Basics of enemy properties](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Battles-‐-Enemies#1-basics-of-enemy-properties)
2. [Position and animation of enemies](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Battles-‐-Enemies#2-position-and-animation-of-enemies)
3. [Flavor text dialog flow control and manipulation](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Battles-‐-Enemies#3-flavor-text-dialog-flow-control-and-manipulation)
4. [Dialog and Attack selection of enemies](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Battles-‐-Enemies#4-dialog-and-attack-selection-of-enemies)
5. [ACT commands on enemies](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Battles-‐-Enemies#5-act-commands-on-enemies)

### Enemy Attacks and Bullets (Menu Attacks too)

An enemie poses no threat without attacks! The attacks may vary in many aspects, from very simple normal attack, to complex mind bending ones, even ones that can mess with the UI and battle box, etc.

<img width="435" height="274" alt="image" src="https://github.com/user-attachments/assets/3d2af3ae-a54c-4374-84b3-48253f2c71a6" />

To teach you how to make attacks since there's several functions on how you manipulate and handle bullets as well as the dodging area, alongside the many modes the player's soul can have, there will be sections dedicated to each and every single one of those features.

You will be working with the scripts `scr_enemie_bullets` and `scr_enemie_attacks` for all your enemy bullets and attack creation stuff.

> [!NOTE]
> If you want to <ins>create more player soul modes</ins>, you will have to mess around with the engine a little bit, check out the [Programmer Manual page](https://github.com/Raylynx-Creations/Undermaker/wiki/Programmer-Manual) for that.

1. [Basics of attack creation properties](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Battles-‐-Enemy-attacks-and-bullets-(Menu-attacks-too)#1-basics-of-attack-creation-properties)
2. [Menu attacks vs Normal attacks (properties)](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Battles-‐-Enemy-attacks-and-bullets-(Menu-attacks-too)#2-menu-attacks-vs-normal-attacks-properties)
3. [Bullet properties and manipulation](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Battles-‐-Enemy-attacks-and-bullets-(Menu-attacks-too)#3-bullet-properties-and-manipulation)
4. [Battle box properties and manipulation (Polygonal box)](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Battles-‐-Enemy-attacks-and-bullets-(Menu-attacks-too)#4-battle-box-properties-and-manipulation-polygonal-box)
5. [Player soul properties and manipulation (Soul modes)](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Battles-‐-Enemy-attacks-and-bullets-(Menu-attacks-too)#5-player-soul-properties-and-manipulation-soul-modes)
6. [Toggling player status effects](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Battles-‐-Enemy-attacks-and-bullets-(Menu-attacks-too)#6-toggling-player-status-effects)

### Player Attacks (FIGHT)

Player attacks are the little mini games that are used to determinate how potent your attack towards the enemy will be, you are able to create your own custom attacks to spice up your game with how the different weapons play out in battle.

<img width="570" height="137" alt="image" src="https://github.com/user-attachments/assets/5cda58d1-b9a2-4040-ac3e-a773c133f8a6" />

You will be working with the script `scr_player_attacks` for all your player attack related stuff.

1. [Basics of player attack properties](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Battles-‐-Player-attacks-(FIGHT)#1-basics-of-player-attack-properties)
2. [Creating a player attack](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Battles-‐-Player-attacks-(FIGHT)#2-creating-a-player-attack)
3. [Handling damage UI animations and enemy function execution](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Battles-‐-Player-attacks-(FIGHT)#3-handling-damage-ui-animations-and-enemy-function-execution)

### Player Flee Events (MERCY - FLEE)

Whenver the player attempts to FLEE from the MERCY menu, an event is triggered, which creates an instance of an animation to define its behavior and if you actually succeed or not in escaping a battle.

<img width="224" height="94" alt="image" src="https://github.com/user-attachments/assets/ba432b1f-25ca-437b-8e0f-0403b62e7052" />

By default a chance is being handled and given to you to define if you actually did manage to flee or not, you can change that autcome in the FLEE event, and play out animations to give life on how you are exactly FLEEing a battle.

1. [Basics of FLEE event properties](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Battles-‐-Player-flee-events-(MERCY-‐-FLEE)#1-basics-of-flee-event-properties)
2. [FLEE chance management and overriding outcome](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Battles-‐-Player-flee-events-(MERCY-‐-FLEE)#2-flee-chance-management-and-overriding-outcome)
3. [FLEE event selection in battles](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Battles-‐-Player-flee-events-(MERCY-‐-FLEE)#3-flee-event-selection-in-battles)

### Battle Backgrounds

Battles come with background to flesh out the ambience in which they are happening and give life to battles, or just have something more entertaining to look at than a plain dark background.

<img width="544" height="234" alt="image" src="https://github.com/user-attachments/assets/610dc8b8-c0f6-40ca-a020-a9e89241b679" />

While making background is not necessary, it's quite easy to make and some functions to start the battle give you a way to start a battle with you defined background.

1. [Basics of battle background properties](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Battles-‐-Battle-backgrounds#1-basics-of-battle-background-properties)
2. [Changing backgrounds in the middle of a battle](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Battles-‐-Battle-backgrounds#2-changing-backgrounds-in-the-middle-of-a-battle)

### Random Encounters (Battle Triggering)

While not necessary for you to setup (in case you want to make a full on somewhat of a story telling story without battles, akin to a visual novel), you can define specific settings and options to make random encounters, specifying a specific combination of enemies, some specific combination of enemies that cannot appear, number of steps to trigger, maximum number of enemies, minimum number of them, etc.

<img width="205" height="181" alt="image" src="https://github.com/user-attachments/assets/2cd233be-96f6-436c-b5a4-2495726ef141" />

> [!TIP]
> It is recommended you have a solid understanding on how Enemies are created and managed as well as Battle Backgrounds since we need enemies to trigger a random battle encounter and a background to give it more life (although background is not mandatory), if you're triggering a battle sequence to just dodge one single attack, then you don't necessarilly need enemies, but you do need an <ins>Enemy Attack</ins> at least.

1. [Configuring and setting up the random encounters](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Battles-‐-Random-encounters-(Battle-triggering)#1-configuring-and-setting-up-the-random-encounters)
2. [Triggering battles without the random encounter system](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Battles-‐-Random-encounters-(Battle-triggering)#2-triggering-battles-without-the-random-encounter-system)
3. [Triggering attack only battles in events](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Battles-‐-Random-encounters-(Battle-triggering)#3-triggering-attack-only-battles-in-events)

### Battle Buttons (Order change and trigger of functions)

Sometimes in battle you want to change the order the player selects the buttons and change the layout to make the buttons be on top of others and you want to bind up and down key presses to move around the new structure of buttons, well that's totally doable with this engine with the use of some special functions, there's just small considerations that you have to take in mind when handling with them.

<img width="284" height="94" alt="image" src="https://github.com/user-attachments/assets/ecb7fae8-f805-46bd-a540-45a76a0de237" />

1. [Changing button order](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Battles-‐-Battle-buttons-(Order-change-and-trigger-of-functions)#1-changing-button-order)
2. [Moving around buttons on the UI (and some other UI elements)](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Battles-‐-Battle-buttons-(Order-change-and-trigger-of-functions)#2-moving-around-buttons-on-the-ui-and-some-other-ui-elements)
3. [Assigning functions to alter the selection order of the buttons](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Battles-‐-Battle-buttons-(Order-change-and-trigger-of-functions)#3-assigning-functions-to-alter-the-selection-order-of-the-buttons)
4. [Making buttons interact with the player on attacks](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Battles-‐-Battle-buttons-(Order-change-and-trigger-of-functions)#4-making-buttons-interact-with-the-player-on-attacks)