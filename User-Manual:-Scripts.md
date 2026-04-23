# Battle scripts

## scr_battle_backgrounds - Battle backgrounds

<img width="544" height="234" alt="image" src="https://github.com/user-attachments/assets/8fc54b03-5d46-40a7-a2e0-2b87fbcfa44b" />

This scripts holds all constants and function to create your own custom battle backgrounds, all you need to do is use the constant to determinate what type of background is gonna be used.

Usually the function takes two parameters being the name being the constant representing the battle background and depth at which the background is gonna be located when drawing, the function then creates an `obj_renderer` (for more information on this object check [obj_renderer page](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Objects#obj_renderer---auxiliar-renderer-object)) which will be in charge of rendering the background at the depth level specified.

Since an object is used to render the background, it contains all properties an object has, but we only care about its depth, and its events that it can run which are step, draw and clean_up, the essential you need to run your own logic for background drawing, inside the function that creates them those methods are assigned so the background can come to life, with the draw method alone should be enough, but for more complex battle backgrounds you can use step method to do the heavy numeric logic and just focus on drawing.

If you're looking to make reactive background so in attacks it behaves differently or generates even bullets for attacks then you can use some global variables to control that or access the properties of the target object or struct so you can control them in a remote way.

More on how to create battle backgrounds is found in the [User Manual: Battle backgrounds page](https://github.com/Raylynx-Creations/Undermaker/wiki/User-Manual:-Battles-‐-Battle-backgrounds).

## scr_random_encounter - Random encounter functions

<img width="205" height="181" alt="image" src="https://github.com/user-attachments/assets/4a32a57e-c533-4bdf-b43d-815b45240bae" />

a

## scr_enemies - Enemies

<img width="477" height="302" alt="image" src="https://github.com/user-attachments/assets/e59a48a7-ad11-4f91-8c48-0e6d432d1ad1" />

a

## scr_enemie_attacks - Enemy normal attacks

<img width="435" height="274" alt="image" src="https://github.com/user-attachments/assets/f06a9500-32db-4cdd-9ffe-547335a59c85" />

a

## scr_enemie_bullets - Enemy bullet behaviors


a

## scr_menu_attacks - Enemy menu attacks


a

## scr_flee_events - Flee events

<img width="224" height="94" alt="image" src="https://github.com/user-attachments/assets/09d20158-c365-446a-ad0b-39ddb9fcf3c6" />

a

## scr_player_attacks - Player attacks

<img width="570" height="137" alt="image" src="https://github.com/user-attachments/assets/a88c77df-81e3-4c43-a984-9ea211bf1ae3" />

a

# Overworld scripts

## scr_cell_functions - Cell option behaviors

<img width="466" height="268" alt="image" src="https://github.com/user-attachments/assets/89e86752-cec9-4fd0-8f50-801ec24682d1" />

a

# Utility scripts

## scr_custom_dialog_functions - Custom user made functions/behaviors

<img width="427" height="151" alt="image" src="https://github.com/user-attachments/assets/777fced5-68a3-4ddc-b588-33e8fe3f3c50" />

a

## scr_item_functions - Item function behaviors

<img width="451" height="351" alt="image" src="https://github.com/user-attachments/assets/673b2e2e-9389-4ddc-8498-f3c4885802e1" />

a

# General scripts

## scr_game_constants - Game constant configuration

<img width="420" height="289" alt="image" src="https://github.com/user-attachments/assets/06e02691-cdfc-4e45-97c9-64f84bb0dd19" />

a

## scr_game_menu - Game menu

<img width="974" height="584" alt="image" src="https://github.com/user-attachments/assets/0486ab59-362d-4389-bd7f-bdd5442c1cf3" />

a

## scr_game_settings - Game settings configuration


a

## scr_get_texts_functions - Auxiliar language text files fetching functions

<img width="478" height="334" alt="image" src="https://github.com/user-attachments/assets/d3e2ec14-896c-4b9c-b9fd-1fc9140dcba2" />

a

## scr_initial_save_file_data - Initial save file configuration

<img width="413" height="163" alt="image" src="https://github.com/user-attachments/assets/693d32ae-2d97-4ea3-9480-36d8f4daae68" />

a

## scr_language_texts - Language translation

a

## scr_room_border_ids - Room border definition


a

## scr_room_music_ids - Overworld room music definition


a