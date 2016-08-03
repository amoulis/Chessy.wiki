
Chess is a game of two players with each one having the same number of pieces at the begining of the game.

Each player has a piece called "king" which if it's captured makes its owner lose the game.

The board is 8x8 squares that means 64 possible positions).

Here are listed the pieces

King (1)  
Queen (1)  
Rook (2)  
Bishop (2)  
Knight (2)  
Pawn (8)  

Each type of piece has its own movement.

King (K), Queen (Q), Rook (R) and Bishop (B):  
111  III  I  I I  
1K1  IQI IRI  B    
111  III  I  I I  

The knight (N) is more tricky:  
X111X  
1 1 1  
11N11  
1 1 1  
X111X  

The Pawn (P) could not always has the same movement:  

  X  
1 1  1  
P P P  

#Thoughts

Ok, so a Piece:  
* has a type
* belongs to a player
* has a state (dead or alive)
* has a position on the board

A new piece can appears on the board (promotion).  
A piece can disappeared from the board (when its taken).

A type has:  
* A wining condition or not (King or not)
* several ways to move
* movements conditions

A piece might be unable to move due to another piece being already on the saure or check condition (only for the king).

A board is 8x8 array or table, with each square having a state (busy or not).
