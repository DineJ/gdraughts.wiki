Gdraughts - Dine JRIDI (dinejridi@gmail.com)


# Description:

Gdraughts is a checkers game program written in python3/GTK3. It is licensed under the GPL version 3 or later (see the file named License)

It is aimed mainly at Linux users but should work on other systems too.

This project aims is to be able to play with all the rules. The main problem is that nobody has a version for each way to play this game. I created a checkers game to answer at that.
<br>
<br>
# Basics rules:
- Pawns can only move and eat forward
- When a pawn moves to the last row, it becomes a queen
- Pawns can move only one square at a time
- Whites are always first
# Opening the application:
![Tool_bar](https://github.com/DineJ/gdraughts/blob/master/Doc/tool_bar.png)
<br>
- A dialog box appears, it allows to load your previous game, if a
save exists
- The button “Close ”, closes the application and save the current game
- The buttons “New game” and “Settings” allow you to configure options
- The button “Help” opens a text to help users
# “New game”:
![New_game](https://github.com/DineJ/gdraughts/blob/master/Doc/new_game.png)<br>
This dialog box offers many choices:
- Level of difficulty
- Who starts the game
- Rules depending on the country:
1. Netherlands, the size of a row is 10, white squares are the squares used, pawn is not in the lower right corner, captures are compulsory, pawns can eat back, pawns can eat a queen, the queen can travel long distances, pawns cannot promote in a roundup
1. France, the size of a row is 10, white squares are the squares used, pawn is not in the lower right corner, captures are compulsory, pawns can eat back, pawns can eat a queen, the queen can travel long distances, pawns cannot promote in a roundup
1. Spain, the size of a row is 8, white squares are the squares used, the pawn is in the lower right corner, captures are compulsory, pawns cannot eat back, pawns can eat a queen , the queen can travel long, pawns cannot promote during a roundup
1. Italy, the size of a row is 8, black squares are the squares used, pawn is in the lower right corner, captures are compulsory, pawns cannot eat back, pawns cannot eat a queen, a queen can travel long, pawns can promote in a roundup
1. England, the size of a row is 8, black squares are the squares used, pawn is not in the lower right corner, captures are compulsory, pawns cannot eat back, pawns can eat a queen, the queen moves only one space, pawns cannot promote during a roundup
# “Settings”:
![Settings](https://github.com/DineJ/gdraughts/blob/master/Doc/settings.png)<br>
This dialog box offers many choices:
- Level of difficulty
- Who starts the game
- The possibilities to play checkers by composing the rules you want, if your country is not listed in the "New game" dialog box:
1. How many squares do you want per row?
1. Which squares you want to play on?
1. Does your pawn have to be in the lower right corner?
1. Captures are compulsory?
1. Can pawns capture back?
1. Are pawns allowed to eat a queen?
1. Does a queen have to move a single space?
1. Can pawns promote during a roundup?
# Help:
![Help](https://github.com/DineJ/gdraughts/blob/master/Doc/help.png)<br>
This dialog is only there to guide and assist users.
# Bord game:
![Bord_Game](https://github.com/DineJ/gdraughts/blob/master/Doc/bord_game.png)<br>
For play a move, it's necessary to click on your pawn that you want to move (its square turns red),after that you have to click on the square where you want to go. If at your first click, the square don't turns red, it's because your move is not allowed.
![Red_Square](https://github.com/DineJ/gdraughts/blob/master/Doc/red_square.png)<br>
<br>
<br>
When a move is compulsory, all the pawns that can move have their squares that are colored green.
![Green_Square](https://github.com/DineJ/gdraughts/blob/master/Doc/green_square.png)<br>
<br>
<br>
Above the game board, messages are displayed to guide you through the game.
<br>
![Message1](https://github.com/DineJ/gdraughts/blob/master/Doc/message_1.png)
<br>
![Message2](https://github.com/DineJ/gdraughts/blob/master/Doc/message_2.png)
<br>
![Message3](https://github.com/DineJ/gdraughts/blob/master/Doc/message_3.png)
# Historical:
![Historical](https://github.com/DineJ/gdraughts/blob/master/Doc/historical.png)<br>
This part is used for players who know the Manoury notation which allows you to redo and analyze the games later. On the right of the checker game, you can see messages appear each time a movement is make. It is the Manoury rating that allows you to redo a game with this list of moves. Black moves are always marked in parentheses, the message is made up of 3 parts:
- part 1, the starting square
- part 2, the information of the move
- part 3, the finishing square

For part 1 and part 3, the notation is as follows. Note the squares 1 by 1 starting with the black side and only on the active squares. Here is a link with photos to explain in more detail.
http://www.ffjd.fr/Web/index.php?page=notation

For part 2, there are 2 things. An "-" which signifies a movement or an "x" which signifies that someone has just eaten.

When someone wins, at the end of the message appears a "+", which means the move that wins the game