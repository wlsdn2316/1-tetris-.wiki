<h1>function.h V.0.10.0 </h1>

<h2>Title()</h2>
Print Title 
<h2>Reset()</h2>
initialize game. 
<h2>Reset_main()</h2> 
map(main) reset (main_org[][] initialize)
<h2>Reset_main_cpy()</h2>
map(copy) reset (main_org[][] initialize)
<h2>Draw_map()</h2>
Print UI 
<h2>Draw_main()</h2>
Print Map 
<h2>New_block()</h2>
Create a new block. 
<h2>Check_key()</h2>
Input key and process accordingly.
<h2>Drop_block()</h2>
Drop block process.
<h2>Check_crush()</h2>
There are two ways to check for collisions.
1. Crashes the specified coordinates
2. Crashes while rotating

<h2>Check_line()</h2>
If a line is full, remove a line and increase score.
<h2>Check_level_up()</h2>
If gain goal score , level up.
<h2>Check_game_over()</h2>
Determine if the game is over.
<h2>Pause()</h2>
Game pause 
<h2>Setcursortype()</h2>
Hide the cursor.
<h2>Gotoxy()</h2>
Reposition cursor.
<h2>Move_left(), Move_right() ,Move_up(), Move_down(), Move_bottom_ratation()</h2>
Block move process
<h2>SetCurInfo()</h2>
Receives and stores cursor information and returns a cursor object
<h2>File_control()</h2>
Open and close the file.
<h2>Init_reset()</h2>
Initialize the variables of reset().
<h2>GenerateNextBlock()</h2>
Create the next block.
<h2>Set_new_block()</h2>
Setting the variables of new_block().

<h2>Set_map_main(), Set_map_cpy(), Get_map_main(), Get_map_cpy()</h2>
main_org : map // values are status.
main_cpy : mpa copy // values are status.

Only accessible as a function.

<h2>move_space()</h2>
If input 'space' key, process it.

<h2>Init_Game()</h2>
Initialization part at game.
<h2>Excute_Game()</h2>
Excute part at game.
<h2>Check_levelup_popup()</h2>
Display level up and speed up when leveling up
<h2>Game_Level_Up()</h2>
Game Difficulty Control
<h2>Cal_Score_Line()</h2> 
Line down one line if the block is full
