# Overworld Objects

> [!IMPORTANT]
> You can define the properties of the objects when you place the object in the rooms on their <ins>creation code</ins>, or if the object is not meant to be placed on the room, you can set the properties when creating instances with <ins>instance_create_depth()</ins> function.

> [!WARNING]
> This documentation doesn't who all the properties (variables) the object has, just the properties that you are allowed to edit and interact with, the others are not important for creating stuff and are often just flags or auxiliar control flow properties for the object to trigger and execute its function correctly. Keep in mind you can still use the default properties objects come with, like depth, sprite_index and others.

## obj_collision - Collision object

<img width="559" height="307" alt="image" src="https://github.com/user-attachments/assets/5f006eed-4972-4743-b443-7c42e24a7326" />

This object is a collision that you can place in the overworld rooms to prevent other objects (like players) to traverse on the area it covers, useful for enclosing areas of rooms so the player or entities don't go out of bounds and for pushable objects to also not go out of some areas, etc.

> [!NOTE]
> Players always collide with collisions with <ins>collision_id = 0</ins>, changing the number makes it so the collision doesn't interact with the player.

Properties:

- <ins>collision_id = 0</ins> - **Integer**: ID given to collision to define what can collide with it, other objects can then be defined which collisions they can collide with by the given IDs of them, it's 0 by default.

Methods:

- <ins>step = undefined</ins>: Method that executes *every step* of the game, used to do some game logic on the collision itself or other objects, it's undefined by default so it does nothing.
- <ins>when_colliding = undefined</ins>: Method that executes whenever the player collides with this object collision, it's undefined by default so it does nothing.

## obj_entity - Entity object

<img width="559" height="307" alt="image" src="https://github.com/user-attachments/assets/58b2aecb-17d2-44e3-8fc0-59ba9b01f846" />

This is an interactible NPC/entity object that can be manipulated to do several interactions with the player, from moving around the rooms, having different sprites, trigger small events, etc. Its main purpose is to be an interactible NPC that usually has dialog to display and interactions.

Properties:

- <ins>collision_ids = [0]</ins> - **Array of Integers**: List of collision IDs which the object can collide with, if the ID is not in the list, the collision will be ignored and won't collide with this entity.
- <ins>can_player_push = false</ins> - **Boolean**: Defines if the player can push this entity (like rocks for a puzzle).
- <ins>can_entities_push = false</ins> - **Boolean**: Defines if other entities can push this entity (like a chain of rocks pushing each other).
- <ins>can_push_entities = false</ins> - **Boolean**: Defines if this entity can push other entitites that are have their <ins>can_entities_push</ins> property set to true, if they have it set to false, they will act as a wall instead.
- <ins>can_overlap = false</ins> - **Boolean**: Defines if other entities that get pushed or placed on top of this entity can overlap on it, staying inside without problems, if false it acts as a wall to them.
> [!NOTE]
> If <ins>can_entities_push</ins> is true, it will be pushed around by other entities until it has no valid pushing area, in which the pushing entity will being to overlap with this entity.
- <ins>can_player_collide = true</ins> - **Boolean**: Defines if the player can collide with this entity, if false all colliding interactions with this entity and the player are ignored (no pushing by the player even if set to true) and the player can pass through it.
- <ins>round_collision_behavior = false</ins> - **Boolean**: Defines the type of collision the entity has, if true then the collision is an oval behavior one instead, harder to push around consistently.
> [!TIP]
> Use this property when the collision of the sprite assigned to the entity has an oval type collision.
- <ins>can_interact = true</ins> - **Boolean**: Defines if the player can interact with the entity with the defined <ins>interaction_key</ins> property, triggering the <ins>interaction</ins> method property, useful in case for some reason you cannot stop triggering the interaction event even when the player doesn't want to keep interacting with it.
- <ins>depth_ordering = true</ins> - **Boolean**: Defines if its depth property should always be defined by its Y position in the room, giving a sense of depth to the object, if false, it won't do that and you can set the depth that you desire, often used like that for pressure plates and other objects that are on the floor, always below other objects.
- <ins>interaction_key = "confirm"</ins> - **String**: Defines the key you can use to trigger the <ins>interaction</ins> method property, **it can only be "confirm", "cancel", "menu" or a single character between "" so an <ins>ord()</ins> function can parse it for use**.

Methods:

- <ins>before_step = undefined</ins>: Method that executes *before every step* of the game, used to do some game logic on the entity itself or other objects, it's undefined by default so it does nothing.
- <ins>step = undefined</ins>: Method that executes *every step* of the game, used to do some game logic on the entity itself or other objects, it's undefined by default so it does nothing.
- <ins>after_step = undefined</ins>: Method that executes *after every step* of the game, used to do some game logic on the entity itself or other objects, it's undefined by default so it does nothing.
- <ins>before_draw = undefined</ins>: Method that executes every step of the game *before the draw* event, used to draw stuff on screen at the depth level of the entity object, it's undefined by default so it does nothing.
- <ins>draw = undefined</ins>: Method that executes every step of the game on the *draw* event, used to draw stuff on screen at the depth level of the entity object, it's undefined by default so it does nothing.
- <ins>after_draw = undefined</ins>: Method that executes every step of the game *after the draw* event, used to draw stuff on screen at the depth level of the entity object, it's undefined by default so it does nothing.
- <ins>interaction = undefined</ins>: Method that executes whenever the player presses the interaction key defined touching this entity, it's undefined by default so it does nothing.
- <ins>when_colliding = undefined</ins>: Method that executes whenever the player collides with this object entity, it's undefined by default so it does nothing.

## obj_interaction - Interaction object

<img width="559" height="307" alt="image" src="https://github.com/user-attachments/assets/5fe8e522-622f-4dde-bf93-db522dc2d7dc" />

The object interaction is like a collision that you can interact with by pressing an interaction key, it shares some properties from the collision object and the entity object, its main purpose it's just be a wall you can interact with and trigger events, not an entity that can move around.

Properties:

- <ins>can_player_collide = true</ins> - **Boolean**: Defines if the player can collide with this interaction object, if false the player can pass through it then.
- <ins>can_entities_collide = true</ins> - **Boolean**: Defines if entity objects can collide with this interaction object, if false the entities can pass through it then.
- <ins>can_interact = true</ins> - **Boolean**: Defines if the player can interact with the entity with the defined <ins>interaction_key</ins> property, triggering the <ins>interaction</ins> method property, useful in case for some reason you cannot stop triggering the interaction event even when the player doesn't want to keep interacting with it.
- <ins>interaction_key = "confirm"</ins> - **String**: Defines the key you can use to trigger the <ins>interaction</ins> method property, **it can only be "confirm", "cancel", "menu" or a single character between "" so an <ins>ord()</ins> function can parse it for use**.

Methods:

- <ins>step = undefined</ins>: Method that executes *every step* of the game, used to do some game logic on the object itself or other objects, it's undefined by default so it does nothing.
- <ins>interaction = undefined</ins>: Method that executes whenever the player presses the interaction key defined touching this interaction object, it's undefined by default so it does nothing.
- <ins>when_colliding = undefined</ins>: Method that executes whenever the player collides with this interaction object, it's undefined by default so it does nothing.

## obj_spawn_point - Spawn point object

<img width="559" height="307" alt="image" src="https://github.com/user-attachments/assets/fcb96f11-3d4c-4ffe-86b4-41ebde040abc" />

This is a special object in the overworld which can be used to mark the spawn point the player should spawn at whenever changing between rooms or loading save points, save points and room transitions require a spawn point object to exist so they can spawn the player in that spot.

> [!IMPORTANT]
> It has no properties or methods, it's purpose is to be an indicator of where in the room the player should spawn in, the direction of this object indicates in which facing direction the player will be looking at when spawining in it. The sprite it uses has 2 subimages which you can specify when placing the object in the room, these change the behavior in which the spawn point does stuff for spawning the player, usually you use the first subimage for the save points and the second for room transitions, although you can use whichever you wish (for save point actually it makes no difference).

<img width="559" height="307" alt="image" src="https://github.com/user-attachments/assets/aca0ab2f-9b9d-46f0-86fa-c86a19aaca29" />

## obj_trigger - Trigger object

<img width="559" height="307" alt="image" src="https://github.com/user-attachments/assets/fe35bcd6-18e8-47a8-b2c8-c8dbb190afc7" />

The object trigger is used to trigger events, dialogues and stuff whenever the player collides with them.

> [!CAUTION]
> it has a mandatory method which you should always define when placing them on rooms or creating them as these will trigger that event always when colliding, **not defining it will result in error**.

Methods:

- <ins>step = undefined</ins>: Method that executes *every step* of the game, used to do some game logic on the object itself or other objects, it's undefined by default so it does nothing.
- <ins>trigger_function</ins> - **MANDATORY**: Method that executes whenever the player collides with it, it's obligatory that you define this method or risk an error crashing your game.

## obj_player_overworld - Player object

<img width="559" height="307" alt="image" src="https://github.com/user-attachments/assets/9096fcd7-43fd-40cc-8f00-48953c2f9ac5" />

The most important object of the game, the overworld player object, this object is the core of the interactions in the overworld, the users interact and move around the player to do all the game.

> [!IMPORTANT]
> The object player's movement animation and movement itself is being handled as if it was in a 30 FPS enviroment, althought the game runs at 60 FPS, this decision was made so so the "Frisk dance" feature looked nice as in 60 FPS it looked bad.

These object has special requirements:
- Must have a sprite assigned that has a designated amount of subimages to represent all sides the player can look at, the amount of subimages is 4 times the amount specified in the <ins>animation_frames</ins> property, by default it's `subimages_amount/4`, so if you have 4 frames of animation per side, your sprite must have 16 subimages, every group of animation following the order *Down, Right, Up, Left*, like this:
<img width="670" height="126" alt="image" src="https://github.com/user-attachments/assets/1734af53-c9e3-4bf8-ae81-2dd760a1cf02" />

- This object must always be present at all times, on battles on overworld, the only exception is on the Game Menu, make sure the player is created when exiting the Game Menu.

Properties:

- <ins>frisk_dance = true</ins> - **Boolean**: Defines if the "Frisk dance" is possible to perform, this movement glitch consists of pressing Up and Down at the same time against a collision upwards, which makes the player jitter in place up and down changing directions every 2 frames (60 FPS).
- <ins>moon_walk = true</ins> - **Boolean**: Defines if the "Moon walk" is possible to perform, this movement glitch consists of pressing Right while Left is being held down, making the player not change direction and therefor walking backwards towards the right, doing a moon walk move.
- <ins>can_run = true</ins> - **Boolean**: Defines if the player is able to run by holding down the Cancel button (being the X key or Shift).
- <ins>round_collision_behavior = false</ins> - **Boolean**: Defines if the collision of the player should behave like a round collision or not.
> [!TIP]
> Use this property when the collision of the sprite assigned to the entity has an oval type collision.
- <ins>can_collide = true</ins> - **Boolean**: Defines if the player can collide with collisions, if false, it ignores all collisions and can pass through them (can't push entities even if they are pushable), this doesn't mean it cannot interact with stuff by pressing the action keys on the objects.
> [!TIP]
> when performing cutscenes that happen in other rooms, it is recommended you set this to false so the player stays in place and you can set its <ins>image_alpha</ins> to 0, until you come back to the main room and you return the control to the player.
- <ins>can_open_menu = true</ins> - **Boolean**: Defines if it can open the menu pressing the Menu key (being C or Control key), if false, it can't open the menu, useful for when you are in a persecution scene and shouldn't allow the player to close their menu.
- <ins>bubble_warning_sprite_index = 0</ins> - **Integer**: Defines the subimage index of the spr_player_bubble_warning_sign sprite to use when entering random encounters, by default there are only 3, so numbers between 0 to 2 inclusive will have different sprites, but you can add more by editing the sprite resource of it.
<img width="472" height="130" alt="image" src="https://github.com/user-attachments/assets/72c30793-1032-47d6-9207-64567c026cf6" />

- <ins>movement_speed = 6</ins> - **Integer**: Movement speed in pixels the player is able to move (remember it moves the amount every 2 frames as it's replicating a 30 FPS enviroment on a 60 FPS game), the rooms are usually by default 640x480, so 6 is the default speed every 2 frames the player moves in these rooms, if your rooms are 320x240 and just viewing them in double size you might want to change this number to 3 or the number of your licking.
- <ins>movement_run_speed = 9</ins> - **Integer**: Movement speed in pixels the player is able to move while running (remember it moves the amount every 2 frames as it's replicating a 30 FPS enviroment on a 60 FPS game).
- <ins>animation_speed = 6</ins> - **Integer**: The animation speed in which the frames of the walking animation change (remember the animation speed is also replicating a 30 FPS enviroment on a 60 FPS game, so the number you place will actually be the double of that, 6 will be actually 12 frames to change frames of the animations).
- <ins>animation_run_speed = 4</ins> - **Integer**: The animation speed in which the frames of the running animation change (remember the animation speed is also replicating a 30 FPS enviroment on a 60 FPS game, so the number you place will actually be the double of that, 4 will be actually 8 frames to change frames of the animations).
- <ins>walk_sprite</ins> - **MANDATORY Sprite resource reference**: Obligatory sprite resource reference that complies with the *requirements* previously established and that will be used for the player itself moving around the rooms, not compling with the requirement may risk crashing the game with an error.
- <ins>run_sprite = undefined</ins> - **Sprite resource reference**: Optional sprite resource reference that complies with the *requirements* previously established and that will be used for the player whenver it is running, not compling with the requirement may risk crashing the game with an error.
- <ins>animation_frames = sprite_get_number(walk_sprite)/4</ins> - **Integer**: Amount of animation frames the walking and running sprite have for every direction the player can move to, being 4 directions always, not specifying correctly the number of frames of the sprite may risk crashing the game with an error.
- <ins>spawn_point_reference = noone</ins> - **Spawn Point instance reference**: Property that must be defined with a spawn point reference to the room you are changin to whenever you change rooms manually using <ins>room_goto()</ins> function, not doing so will have the player stay in the absolute coordinates of the room, which may be a good or bad thing depending of your needs.

Methods:

- <ins>player_sprite_reset</ins> - **DO NOT MODIFY**: Method used to reset the player's sprite and set the direction it will look at.
  - Parameters:
    - <ins>_direction = 0</ins> - **Integer**: Direction the player will be facing, it takes numbers between 0 and 3 inclusive, representing *0 - Down, 1 - Right, 2 - Up, 3 - Left*.
- <ins>player_anim_stop</ins> - **DO NOT MODIFY**: Method used to reset the player's sprite's current animation, keeping the direction it's facing, call without parameters.

# Basic overworld objects

## obj_item_box - Item box object

<img width="559" height="307" alt="image" src="https://github.com/user-attachments/assets/02e56f7e-69d8-4051-a175-911427202f8c" />

Item box which you can place around so the player has a box where they can place items inside for later use or storing.

The properties and methods of this object are the same as the [entity object](#obj_entity---entity-object), only one is added to the object for its specific behavior, **the interaction method is already defined as well, DO NOT MODIFY IT**.

Properties:

- <ins>box_inventory_id = 0</ins> - **Integer**: This is the ID of the Box list of items that the box is connected to, there can be more than one item box list, check out [Game configuration and settings](https://github.com/Cezar-Andrade/Undermaker/wiki/User-Manual:-Game-configuration-and-settings) for more information on it, defaults to 0, the main box.

## obj_save_point - Save point object

<img width="559" height="307" alt="image" src="https://github.com/user-attachments/assets/65bf19bd-743c-4bcf-ace5-4c71905ad7d1" />

The iconic save point where the player can fully heal their HP and save the game.

The properties and methods of this object are the same as the [entity object](#obj_entity---entity-object), only one is added to the object for its specific behavior, **the interaction method is already defined as well, DO NOT MODIFY IT**.

Properties:

- <ins>spawn_point_instance</ins> - **MANDATORY Spawn Point instance reference**: Spawn point instance reference used for the save point to save the game and spawn the player in there when the game is loaded back to the save file, MUST be defined in the room it's in.

# Battle objects

## obj_battle_bullet - Bullet object

<img width="564" height="302" alt="image" src="https://github.com/user-attachments/assets/8269fb71-d047-4bca-9cd1-dcd2c74688b5" />

a

## obj_battle_platform - Platform object

<img width="564" height="302" alt="image" src="https://github.com/user-attachments/assets/10e4c038-acfa-4bf8-9398-e16235f2d717" />

a

## obj_battle_box - Box/Arena object

<img width="564" height="302" alt="image" src="https://github.com/user-attachments/assets/b6af389a-cd77-41f0-8cc8-dfe97189e061" />

a

## obj_battle_button - Button object

<img width="564" height="302" alt="image" src="https://github.com/user-attachments/assets/ce370090-1db6-46e3-bf35-39ff6bae0ea6" />

a

## obj_player_battle - Player's soul object

<img width="564" height="302" alt="image" src="https://github.com/user-attachments/assets/23b9aeb7-64e5-4bcf-8239-e9a510574276" />

a

# Special objects

## obj_renderer - Auxiliar renderer object

<img width="564" height="302" alt="image" src="https://github.com/user-attachments/assets/259f7de3-b763-4181-a5cb-00b4fcfb68dc" />

a