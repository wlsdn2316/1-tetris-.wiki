<h1>function.h V.0.5.0 </h1>

<h2>title()</h2>
Print Title 
<h2>reset()</h2>
initialize game. 
<h2>reset_main()</h2> 
map(main) reset (main_org[][] initialize)
<h2>reset_main_cpy()</h2>
map(copy) reset (main_org[][] initialize)
<h2>draw_map()</h2>
Print UI 
<h2>draw_main()</h2>
Print Map 
<h2>new_block()</h2>
Create a new block. 
<h2>check_key()</h2>
Input key and process accordingly.
<h2>drop_block()</h2>
Drop block process.
<h2>check_crush()</h2>
There are two ways to check for collisions.
1. Crashes the specified coordinates
2. Crashes while rotating

<h2>check_line()</h2>
If a line is full, remove a line and increase score.
<h2>check_level_up()</h2>
If gain goal score , level up.
<h2>check_game_over()</h2>
Determine if the game is over.
<h2>pause()</h2>
Game pause 
<h2>setcursortype()</h2>
Hide the cursor.
<h2>gotoxy()</h2>
Reposition cursor.
<h2>move_left(), move_right() ,move_up(), move_down(), move_bottom_ratation()</h2>
Block move process
<h2>setCurInfo()</h2>
Receives and stores cursor information and returns a cursor object
<h2>file_control()</h2>
Open and close the file.
<h2>init_reset()</h2>
Initialize the variables of reset().
<h2>generateNextBlock()</h2>
Create the next block.
<h2>set_new_block()</h2>
Setting the variables of new_block().