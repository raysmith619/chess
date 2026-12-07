# Chess notes
## Introduction
I started this work to explore working with chess in the programming world.  My intention was not to compete
with the major chess programs available. Please consider my program as a chess game viewer, similar to a video player to review
one's own games or those of greats.  My inspiration was my friend John's Java Script program to display some simple
chess checkmate examples.  I'm still humbled by the fact that his whole program is executable directly from my email!
My first progress was the display of chessboard positions.  The input consists of the, incomplete, FEN chess notation.  Showing that
"laziness is the mother of invention", I added support for a few pieces on the board, e.g., ':Kc1Qe1kh7 w' for white king at c1,
white queen at e1, black king at h7 with white to move.

## Operation
The code is in the /src directory.  We require the pip install of my graphics_braille module.  **Because of my lazyness, only the wxpython version of my program supports display and control using the algebraic notation game display.** 
To run the tkinter version use the following, from the /src directory:
```
py chess_game_show.py
```
To run the wxpython version of the program use the following command:
```
py wx_chess_central_show.py
```
Because of some hard to address issues, there are a number of errors during startup, which are mostly benign.
 I confess that I've not pushed my latest updates of graphics_braille to pypi.  My latest listing is at the end of
 this document.
 
## Goals
My intention is to develop some tools to interpret, execute, and display chess games/situations.  While not striving to produce
chess machinery, I hope to experiment a lot.  With the potential of producing serious chess machinery
with reasonable display capabilities, I hope to separate display from execution.  I hope to provide support for the blind,
similar to my work in 



### Some views
The first display code uses Python's tkinter module, which still works in a reduced capacity.  I have migrated
to wxPython, mainly because wxPython is more compatible with todays screen readers
such as JAWS and NVDIA.  My guess is that tkinter predates the modern APIs that aid
screen readers and other accessibility code which benefits the blind.
#### Chess Board Display
![Simple Chess Display](Docs/simple_chess_board_wp.png)

#### Display Chess Move Direction
The following is a screen shot demonstrating our attempt to enhance the view, especially the novice chess
player by enhancing the view by emphasizing the move just made.  We depict by a line of colored arrows from the
move's piece origin square to the destination square.
![Chess Move Direction Display](Docs/Display_Move_Direction.png)

## Chess Attributes / Views
Although the game of chess is intertwined with different aspects we
can divide to conquer.   The following divisions have been helpful to me.

### Chess Notation Review - Record of the game
Chess notation is important because, using it we can present and preserve the complete
history of the game.  In a relatively few characters, we can see exactly
how the great chess grandmaster Alexander Alekhine defeted Paul Saladin Leonhardt
on July 23 1910.  Before we review the popular algebraic notation below, remind ourselves
of other notations such as the Descriptive notation (e.g NB3 - knight to biship 3,
Nf3 in Algebraic).  Note, possibly the most concise notation, may be Telegraph
in which each move is represented by four digits which specify the origin square file and rank
with the first two digits and the destination square with the second two digits.  A much more
extensive list and description of chess notation can be found other places, e.g. Wikipedia: https://en.wikipedia.org/wiki/Chess_notation#:~:text=Some%20special%20methods%20of%20notation,into%20a%20composite%20Latin%20word.

#### Algebraic Notation
It is often helpful to facilitate the input and output of chess moves and positions.
We will restrict ourselves to what is termed algebraic notation.
* squares: <lowercase letter a-h
   denoting file (column) 1-8 from left to right from white's view>
   <digit 1-8 denoting rank (row) from bottom to top fom white's view>
   - a1 - white square at left, lower corner of board from white's view
   - h8 - white square at right, upper corner of board from whites view
* piece in square:
  - letter k,q,r,b,n,p for black king,queen,rook,knight,pawn
  -        K,Q,R,B,N,P for white king,queen,rook,knight,pawn
    - Ka1 - white king at square a1
    - ka1 - black king at square a1
* chess move: <Upper case piece K,Q,R,B,N,P><destination square>
  - Kf1 - king moves to f1. (color is determined by who (white or black) is movine
* chess move abreviations: specification is usually abreviated
  - In pawn moves the the explicit piece letter is omitted
  - The orig square is omitted and determined by what piece(s) can move to
    the destination.
  - If more than one piece of the specified type and
    current color can move to the destination, file/rank specifications,
    following the Piece letter are used.

#### Move Notation Parsing
Our primary interest
is in the process of interpreting the abreviations and determining the exact move
specification.  Algebraic notation, unlike Long Algebraic
has a number of abbreviations which provide significant space savings. This is
important because the notation is used constantly in chess play, by chess players
writing down every move.
My description below is a compromise.  My hope is to present to two
audiences, the chess player with little or no programming knowledge and the programmer
with little or now chess knowledge.  I appologize for going over areas that the
reader knowledge or experience exceeds my own.
##### What's in a move
A chess move changes the game state.  In general this state involves the movement of
a chess piece from an origin square to a destination square, possibly involving a capture,
or check/mate or game result.
###### move information
   - Piece (e.g King, Queen, Pawn)
   - Original square (e.g. e1)
   - Destination square
   - Special move (e.g., castle)
   - Optional information (could be infered, but nice to see)
      - capture
      - check / checkmate
      - game result (e.g., 1-0 white win)

###### Our parsing attack
   - Two parts
        - Look at specification alone, with little or no board information
        - Take initial results, combine with board information to complete parsing
   - Notation alone
      - Peal specification like an onion
      - start from right end, removing parts if/when found
         - gather game information off right end
         - Check if check(+), or checkmate(#)
         - Check for special moves, castle (O-O,O-O-O) - done if so
         - Gather destination square
              - file+rank   (e.g., e4)
              - file        (e.g., e:d)
      - starting from left
           - gather piece  (e.g. Knight(N) from Nf3)
                - if no piece, assume pawn move (e.g., e4)
           - collect piece modifier to disambiguate from possibles, e.g., Nbd7
      - After specification parsing we generally know the following:
         - Game result
         - check/checkmate
         - capture
      The previous results could be inferred by the complete parsing + board info
         - Piece type (not including whose move)
         - Destination square or file
         - Special move
    
   - Complete parsing, using board information
   In general the parsing at this point completes the determination of the following:
      - piece(s) to be moved
      - origin square(s) - castle has two
      - destination square(s)
   Parsing steps, using board information: 
        - if castle, complete castle parsing: board info: whose move
        - Complete piece determination: board info: whose move        
        - Complete parsing destination square: resolve file-only spec
        - Complete parsing origin square: board info: what pieces in what squares,
          can move/capture to destination sq
        


##### Programming composition
Because chess move notation is so visible in the process of playing and displaying
chess we have placed our notational move parsing in a class **ChessMoveNotation**.
The primary functions used in parsing a move specification are **decode_spec_parts**
and **decode_complete**.  The function **decode_spec_parts** parses out what can be done with little or no knowledge of the board status  The function **decode_complete** takes the
results of **decode_spec_parts**, plus board knowledge and completes the move spec
parsing.

#### Testing
As part of self testing the chess_move_notation.py file, we produce listings of the various
parts of the process.
##### Just notation parts partial listing
```
move  1:  notation CMN: Nf3  white type:n dest_sq:f3
           notation CMN: Nf6  black type:n dest_sq:f6
 move  2:  notation CMN: c4  white type:p dest_sq:c4
           notation CMN: g6  black type:p dest_sq:g6
 move  3:  notation CMN: Nc3  white type:n dest_sq:c3
           notation CMN: Bg7  black type:b dest_sq:g7
 move  4:  notation CMN: d4  white type:p dest_sq:d4
           notation CMN: O-O  black castle king side dest_sq:None
 move  5:  notation CMN: Bf4  white type:b dest_sq:f4
           notation CMN: d5  black type:p dest_sq:d5
 move  6:  notation CMN: Qb3  white type:q dest_sq:b3
           notation CMN: dxc4  black orig_sq_file:d dest_sq:c4 capture
 move  7:  notation CMN: Qxc4  white type:q dest_sq:c4 capture

```
##### Including partial parse plus using board inforamtion
```
 move  1:  notation CMN: Nf3  white type:n dest_sq:f3
 move  1:  +bd info CMN: Nf3  white N orig_sq:g1 dest_sq:f3
           notation CMN: Nf6  black type:n dest_sq:f6
           +bd info CMN: Nf6  black n orig_sq:g8 dest_sq:f6
 move  2:  notation CMN: c4  white type:p dest_sq:c4
 move  2:  +bd info CMN: c4  white P orig_sq:c2 dest_sq:c4
           notation CMN: g6  black type:p dest_sq:g6
           +bd info CMN: g6  black p orig_sq:g7 dest_sq:g6
 move  3:  notation CMN: Nc3  white type:n dest_sq:c3
 move  3:  +bd info CMN: Nc3  white N orig_sq:b1 dest_sq:c3
           notation CMN: Bg7  black type:b dest_sq:g7
           +bd info CMN: Bg7  black b orig_sq:f8 dest_sq:g7
 move  4:  notation CMN: d4  white type:p dest_sq:d4
 move  4:  +bd info CMN: d4  white P orig_sq:d2 dest_sq:d4
           notation CMN: O-O  black castle king side dest_sq:None
           +bd info CMN: O-O  black castle king side orig_sq:e8 dest_sq:g8
 move  5:  notation CMN: Bf4  white type:b dest_sq:f4
 move  5:  +bd info CMN: Bf4  white B orig_sq:c1 dest_sq:f4
           notation CMN: d5  black type:p dest_sq:d5
           +bd info CMN: d5  black p orig_sq:d7 dest_sq:d5
 move  6:  notation CMN: Qb3  white type:q dest_sq:b3
 move  6:  +bd info CMN: Qb3  white Q orig_sq:d1 dest_sq:b3
           notation CMN: dxc4  black orig_sq_file:d dest_sq:c4 capture
           +bd info CMN: dxc4  black p orig_sq:d5 dest_sq:c4 capture
 move  7:  notation CMN: Qxc4  white type:q dest_sq:c4 capture
 move  7:  +bd info CMN: Qxc4  white Q orig_sq:b3 dest_sq:c4 capture
           notation CMN: c6  black type:p dest_sq:c6
           +bd info CMN: c6  black p orig_sq:c7 dest_sq:c6
 move  8:  notation CMN: e4  white type:p dest_sq:e4
 move  8:  +bd info CMN: e4  white P orig_sq:e2 dest_sq:e4
           notation CMN: Nbd7  black type:n dest_sq:d7
           +bd info CMN: Nbd7  black n orig_sq:b8 dest_sq:d7
```
##### Just the completed move parsing state
```
 move  1:  +bd info CMN: Nf3  white N orig_sq:g1 dest_sq:f3
           +bd info CMN: Nf6  black n orig_sq:g8 dest_sq:f6
 move  2:  +bd info CMN: c4  white P orig_sq:c2 dest_sq:c4
           +bd info CMN: g6  black p orig_sq:g7 dest_sq:g6
 move  3:  +bd info CMN: Nc3  white N orig_sq:b1 dest_sq:c3
           +bd info CMN: Bg7  black b orig_sq:f8 dest_sq:g7
 move  4:  +bd info CMN: d4  white P orig_sq:d2 dest_sq:d4
           +bd info CMN: O-O  black castle king side orig_sq:e8 dest_sq:g8
 move  5:  +bd info CMN: Bf4  white B orig_sq:c1 dest_sq:f4
           +bd info CMN: d5  black p orig_sq:d7 dest_sq:d5
 move  6:  +bd info CMN: Qb3  white Q orig_sq:d1 dest_sq:b3
           +bd info CMN: dxc4  black p orig_sq:d5 dest_sq:c4 capture
 move  7:  +bd info CMN: Qxc4  white Q orig_sq:b3 dest_sq:c4 capture
           +bd info CMN: c6  black p orig_sq:c7 dest_sq:c6
 move  8:  +bd info CMN: e4  white P orig_sq:e2 dest_sq:e4
           +bd info CMN: Nbd7  black n orig_sq:b8 dest_sq:d7
```

### Board display
We provide a graphical chess board display, seen above, using python's tkinter module.
for implementation.
While many chess players will desire a graphic display of the chess board, many
times we prefer a faster, more compact, display.  We provide a printed display, currently
targeted to the blind, to create embossed Braille.  Note that the Braille software we know of
compresses multiple spaces into a single space.  To avoid that compression, with the accompanied
loss of geometry, we use characters quote('), back-quote(`),
and comma(,) which Braille into "space-like", single dot representations.  If time and energy permits, we
plan to provide an alternate printable format for the sighted viewers.
##### Board representations for a fiew moves
```
After Move: 1 white Nf3
8: [ r] [ n] [ b] [ q] [ k] [ b] [ n] [ r]
7: [ p] [ p] [ p] [ p] [ p] [ p] [ p] [ p]
6: ```` '''' ```` '''' ```` '''' ```` ''''
5: '''' ```` '''' ```` '''' ```` '''' ````
4: ```` '''' ```` '''' ```` '''' ```` ''''
3: '''' ```` '''' ```` '''' [.n] '''' ````
2: [.p] [.p] [.p] [.p] [.p] [.p] [.p] [.p]
1: [.r] [.n] [.b] [.q] [.k] [.b] '''' [.r]
------------------------------------------
 , , a ,, b ,, c ,, d ,, e ,, f ,, g ,, h ,

After Move: 1 black Nf6
8: [ r] [ n] [ b] [ q] [ k] [ b] ```` [ r]
7: [ p] [ p] [ p] [ p] [ p] [ p] [ p] [ p]
6: ```` '''' ```` '''' ```` [ n] ```` ''''
5: '''' ```` '''' ```` '''' ```` '''' ````
4: ```` '''' ```` '''' ```` '''' ```` ''''
3: '''' ```` '''' ```` '''' [.n] '''' ````
2: [.p] [.p] [.p] [.p] [.p] [.p] [.p] [.p]
1: [.r] [.n] [.b] [.q] [.k] [.b] '''' [.r]
------------------------------------------
 , , a ,, b ,, c ,, d ,, e ,, f ,, g ,, h ,

After Move: 2 white c4
8: [ r] [ n] [ b] [ q] [ k] [ b] ```` [ r]
7: [ p] [ p] [ p] [ p] [ p] [ p] [ p] [ p]
6: ```` '''' ```` '''' ```` [ n] ```` ''''
5: '''' ```` '''' ```` '''' ```` '''' ````
4: ```` '''' [.p] '''' ```` '''' ```` ''''
3: '''' ```` '''' ```` '''' [.n] '''' ````
2: [.p] [.p] ```` [.p] [.p] [.p] [.p] [.p]
1: [.r] [.n] [.b] [.q] [.k] [.b] '''' [.r]
------------------------------------------
 , , a ,, b ,, c ,, d ,, e ,, f ,, g ,, h ,

After Move: 2 black g6
8: [ r] [ n] [ b] [ q] [ k] [ b] ```` [ r]
7: [ p] [ p] [ p] [ p] [ p] [ p] '''' [ p]
6: ```` '''' ```` '''' ```` [ n] [ p] ''''
5: '''' ```` '''' ```` '''' ```` '''' ````
4: ```` '''' [.p] '''' ```` '''' ```` ''''
3: '''' ```` '''' ```` '''' [.n] '''' ````
2: [.p] [.p] ```` [.p] [.p] [.p] [.p] [.p]
1: [.r] [.n] [.b] [.q] [.k] [.b] '''' [.r]
------------------------------------------
 , , a ,, b ,, c ,, d ,, e ,, f ,, g ,, h ,

...

After Move: 41 white Kc1
8: ```` [.q] ```` '''' ```` '''' ```` ''''
7: '''' ```` '''' ```` '''' [ p] [ k] ````
6: ```` '''' [ p] '''' ```` '''' [ p] ''''
5: '''' [ p] '''' ```` [.n] ```` '''' [ p]
4: ```` [ b] ```` '''' ```` '''' ```` [.p]
3: '''' [ b] [ n] ```` '''' ```` '''' ````
2: [ r] '''' ```` '''' ```` '''' [.p] ''''
1: '''' ```` [.k] ```` '''' ```` '''' ````
------------------------------------------
 , , a ,, b ,, c ,, d ,, e ,, f ,, g ,, h ,

After Move: 41 black Rc2# 0-1
8: ```` [.q] ```` '''' ```` '''' ```` ''''
7: '''' ```` '''' ```` '''' [ p] [ k] ````
6: ```` '''' [ p] '''' ```` '''' [ p] ''''
5: '''' [ p] '''' ```` [.n] ```` '''' [ p]
4: ```` [ b] ```` '''' ```` '''' ```` [.p]
3: '''' [ b] [ n] ```` '''' ```` '''' ````
2: ```` '''' [ r] '''' ```` '''' [.p] ''''
1: '''' ```` [.k] ```` '''' ```` '''' ````
------------------------------------------
 , , a ,, b ,, c ,, d ,, e ,, f ,, g ,, h ,
 
```
##### Latest attempt for printable board of the sighted
Sadly the file and pasted versions of the output do not reflect
the same spaceing shown in the live printed output.  Work will
continue.
```
8: ♜  ♞  ♝  ♛  ♚  ♝  ♞  ♜ 
7: ♟  ♟  ♟  ♟  ♟  ♟  ♟  ♟ 
6: □  :  □  :  □  :  □  : 
5: :  □  :  □  :  □  :  □ 
4: □  :  □  :  □  :  □  : 
3: :  □  :  □  :  □  :  □ 
2: ♙  ♙  ♙  ♙  ♙  ♙  ♙  ♙ 
1: ♖  ♘  ♗  ♕  ♔  ♗  ♘  ♖ 
--------------------------
   a  b  c  d  e  f  g  h

8: □  :  □  :  □  :  □  : 
7: :  □  :  □  :  □  :  ♚ 
6: □  :  □  :  □  :  □  : 
5: :  □  :  □  :  □  :  □ 
4: □  :  □  :  □  :  □  : 
3: :  □  :  □  :  □  :  □ 
2: □  :  □  :  □  :  □  : 
1: :  □  ♔  □  ♕  □  :  □ 
--------------------------
   a  b  c  d  e  f  g  h

```
###  Board physics
The board contents and opperation should be distinct from the display because
in chess, one often needs to have insight about board positions that never
occurr or are displayed.  For example one might want to know all the possible
moves a piece can make, so as to pick the most advantageous one.
We place most of this operation in a class **Chessboard**, residing in chessboard.py.
A partial list of contents for this class includes initial piece setup,
the current board pieces/locations, which pieces have moved, history of moves to
support "undo" or aid in checking for *en passant*. Some things such as the board size, number of rows
and columns, is set to facilitate the possiblility of chess variants or other games.

#### Piece Movement
As a subsection of "Board Physics" we consider chess piece movement.  We encapsulate
this in the class **ChessPieceMovement**, contained in chess_piece_movement.py.  This
class's most visible function is **get_move_to_sqs**, which returns all the squares
to which a particular piece may move, including any possible captures.  Note that
as in other partitioned systems, this function often has to refer to external
objects such as the Chessboard.
##### Plan for piece movement specificaiton
Our attempt is to provide a concise specification of permissible piece movement, that
is for a specified piece on a specified square, the complete list of squares to which
that piece may move on the current move.  In general we specify,for each piece type, a list of possible directions, change in x(horizonal squares) plus change in y(vertical squares).
The direction changes for black are reversed for the y direction.  As an optimization, because all the
non-pawn direction
lists are symetric (for every entry (x,y) there is a (x,-y), we just add an extra list for the black pawns.
We just choose the black pawn list for black pawns.
Each piece type has
a number of repitions:
  - king, queen, rook, biship: number of row/column in board
  - king, knight: 1
  - pawn:
    - first move: 2 only in dirs labeled "move"
    - after: 1
  - special: king has extra moves possible with castling
- modifications:
Note that these direction repitions are modified by board conditions such as:
  - direction repition is "stopped" at board edge. 
  - direction repition is "stopped" by a piece in the path, keeping the occupied square
 occupied by an opponent, but rejecting the square if occupied by a piece of own color.
  - pawns, diagonal movement i.e., capture, repition in all cases, is set to 1.

We found a bug - the lack of the restriction, limiting pawn movement on the diagonals
to one.
This bug was demonstrated by a position with the black king on e5 and a white
pawn on its initial square of b2.  The move analyzer erroneously allowed the
white pawn, in its initial square, an optional two moves on the diagonal b2-c3-d4.
This erroneously limited the king move, excluding the valid square d4.

The following small code section impliments the similarity between the moves of king, queen, rook
and bishop.  In particular, the direction list for the queen is created by adding
the direction list for the rook and the bishop.  The direction list for the king
equals that of the queen but the repition for the king is 1.
```
    piece_type_dir_d["q"] =  piece_type_dir_d["r"] + piece_type_dir_d["b"]
    piece_type_dir_d["k"] = piece_type_dir_d["q"] # only one sq
```

Most of the chess piece move ideas mentioned above are implemented in the larger code segment below.
#### code from chess_piece_movement.py
```
class ChessPieceMovement:

    """
    Piece movement
    The following determines the possible piece movement.
    In general, a piece's possible movement is specified by:
        1. list of directions each of the form (x,y,special)
            x is change in file(column)
            y is change in rank(row) (as viewed by white)
            special: "move" - use only if a move
                    "capture" - use only if a capture
        2. repition, number of times which the direction change
           can be applied.
            The number of repititions depends on piece type.
                In the case of pawns: 2 for first move, else 1
                In case of knight: 1
                Others: number of rows or columns
    by piece or piece capture, if different than move
    arranged in clockwise, starting by up/to right
    NOTE: change is in the "forward" direction, negated for black
           As, except for pawns, the lists are symetric in y for
           content - For efficiency/clarity, we provide
           a black pawn list "p-black" which replicates the "p"
           entry with y negated
    As for dir "capture" entries, these entries take effect if
    and only if their use can effect a capture, i.e., the
    destination square is occupied by an opponent.
    EP capture is effect, if the previous opponent move is a
    2-square pawn move jumping the capture square. 
    """      
    piece_type_dir_d = {
        # lists of tuples
        #   PAIR: (X,Y) or TRIPLE: (x,y,"capture"/"move")
        #   "capture" only if move is a capture
        #   "move" only move is not capture
        #   default: move, if empty or capture if not empty
        # pawn:
        #       rep: first move 1, else 2
        "p" : [(0,1,"move"),
               (-1,1, "capture"), (1,1,"capture")],
        # black pawn MUST equal "p" with y entries negated
        "p-black" : [(0,-1,"move"),
            (-1,-1, "capture"), (1,-1,"capture")],
        
        "n" : [(1,2), (2,1), (2,-1), (1,-2),
               (-1,-2), (-2,-1), (-2,1), (-1,2)],
        "b" : [(1,1), (1,-1), (-1,-1), (-1,1)],
        "r" : [(0,1), (1,0), (0,-1), (-1,0)],
    }
    piece_type_dir_d["q"] =  piece_type_dir_d["r"] + piece_type_dir_d["b"]
    piece_type_dir_d["k"] = piece_type_dir_d["q"] # only one sq

```

# File Summary
  - chess_board_display - ChessboardDisplay - provides a graphical view of the chessboard
  - chessboard.py - Chessboard - provides support of chess state manipulations
  - chess_save_unit.py - ChessSaveUnit - contents indicating a chess move, with the primary
  supporting undo
  - chess_move.py - ChessMove - support the process of making one chess move
  - chess_piece_movement - ChessPieceMovement - contains knowledge on how pieces move
  - chess_move_notation.py - ChessMoveNotation - facilitates parsing chess move specifications

## Brief listing of document files (Docs directory)
- display .png files
- extended listing / log files 
## resource_lib
### Common files / support for other projects
Contains files used to support other projects.
Provides logging, tracing, properties support.


### Brief listing of source files (src directory) with purpose.
- select_error.py General local, to our program/game, error class
- select_trace.py class SlTrace
  * trace/logging package
  * derived from smTrace.java (ours)
  * properties file support

## Program Structure / Design Considerations
Somewhat midway in this program's evolution I created two paths - 1st based on Tkinter for GUI, 2nd based on wxPython.  The Tkinter route was primarily because Tkinter is well known and is provided in the Python installation.  The wxPython route was based on the fact that Tkinter does not provide easy access to screen readers which facilitate access by the blind.  I wanted to progress simultaneously on both paths.  My approach has been to create, where the wxPython path required differences, a file with a "wx_" prefix.  An example is that Tkinter main program is "chess_game_game_show.py" while the wxPython main program file is "wx_chess_game_show.py".
While I have attempted to continue development of both paths, I have moved most development towards wxPython.  Some features, notably the ChessGotoMove display/control through a game notation frame is only in the wxPython path.
### Command distribution
Using CentralData (central_data.py) to centralize commands and game state.
Requests originate from (ChessGameDisplay (wx_chess_game_display.py) and
ChessGotoMove) are directed to CentralData and then
are sent to ChessGameDisplay and/or ChessGotoMove.

#### Latest Game Display Example
![Including GotoMove](Docs/Chess_Display_with_Goto_plus_Help.png)

### Simple Chess Display Program Structure
chess_game_show.py contains user control commands display the game.  These commands are sent to a ChessGameDisplay object(chess_game_display.py/wx_chess_game_display.py) which generates and modifies the status of the game display.  ChessGameDisplay invokes and communicates with ChessGotoMove(wx_chess_goto_move.py) which displays the game state as the list of game moves displayed in Chess Algebraic Notation, e.g., "16. Bc5 Rfe8+".  The user may, through the ChessGotoMove list GUI control, the game move location.  One ChessGotoMove keyboard command, h for help, displays list of commands.

### ChessGameDisplay Menu Control
- ChessGameDisplay controls menus, buttons, title, board and chess pieces display and update.
- CgdFrontEnd(cgd_front_end.py/wx_cgd_front_end.py) - interface between ChessGameDisplay and CgdMenus
- CgdMenus(cgd_menus.py/wx_cgd_menus.py) - connects Menu selection and actions
   * Top Menus
     ```
        # Settings for each menu heading    
        menus_settings = {
            "file" : {"heading" : "File"},
            "scanning" : {"heading" : "S&canning"},
            "settings" : {"heading" : "Settings"},
            "game" : {"heading" : "Game"},
            "enter moves" : {"heading" : "Enter Moves"},
            "auxiliary" : {"heading" : "Auxiliary"},
        }
       ```
      
   * Menus Items
        ```
        """ menus_items defines all the menu drop downs
        SEP - specifies a separator line
        
        "name" specifies name and heading
        if value is a str the heading == name
        else name is a tuple with
            name = tuple[0]
            heading = tuple[1]
            
        "cmd" - action command
                fte - link to CgdFrontend which, in turn
                      links to ChessGameDisplay
        """
        fte = self.fte
        SEP = {"sep": "sep"}    # Menu item separator

          
        menus_items = {
            "file":
                [
                {"name" : "Open",  "cmd" : fte.cmd_file_open},
                {"name" : "Save",  "cmd" : fte.cmd_file_save},
                SEP,
                {"name" : "Log",   "cmd" : fte.cmd_file_log_file},
                {"name" : "Properties",   "cmd" : fte.cmd_file_properties_file},
                SEP,
                {"name" : "E&xit",  "cmd" : fte.cmd_file_exit},
                ],
            "scanning" :
                [
                {"name" : "Help",    "cmd" : fte.scan_help_cmd},
                {"name" : "Files",   "cmd" : fte.cmd_scanning_files},
                {"name" : "Game &S", "cmd" : fte.setting_game_start_cmd},
                {"name" : "Game &E", "cmd" : fte.setting_game_end_cmd},
                ],

            "settings" :
                [
                {"name" : ("hd","Window"), "cmd" : fte.settings_window_cmd},
               ],
            "game" :
                [
                {"name" : "Help", "cmd" : fte.game_help_cmd},
                {"name" : "New Game", "cmd" : fte.new_window_cmd},
                {"name" : "Enter FEN", "cmd" : fte.enter_fen_cmd},
                {"name" : "Goto Move", "cmd" : fte.goto_move_cmd},
                {"name" : "Print FEN", "cmd" : fte.print_fen_cmd},
                {"name" : "P&rint Game", "cmd" : fte.print_game_cmd},
                ],
            "enter moves" :
                [
                {"name" : "Help", "cmd" : fte.enter_moves_help_cmd},
                {"name" : "Enter Moves", "cmd" : fte.enter_moves_cmd},
                ],
            "auxiliary" :
                [
                {"name" : "Trace", "cmd" : fte.trace_menu},
                ],
            
        }

        ```
### File Scanning
File scanning is the process of automatically processing a number of chess (PNG) files,
displaying each of the games found.  We fold each game in to the wx_chess_game_show.py
user based processing.  The control flow is as follows:
#### File Scanning functional flow
 * user-command event from ChessGameDisplay Menu: Scanning-->Files
   - cmd_scanning_files()
     - is_scanning = True - Set scanning files mode
     - display_dispatch("loop_play") - send looping command to wx_chess_game_show
 * wx_chess_game_show.py - user command parsing, game control
    - display_cmd_proc(cbdisp, cmd, ...) - parse/dispatch commands
    - loop_game()
        - ChessGameDisplay.start_looping(do_looping)
           - is_looping = True  - Set game-move looping
           - loop_fun - store processing function for each move
           - make first loop call 
 * ChessGameDisplay - Board Display, Reporting fields
 * ChessGotoMove - Game History Display

# Existing Issues
## Listing of wx_chess_central_show.py
Some of issues are with my problems with the usage of the text-to-speech module pyttsx4 which I have used in my graphics_braille module.

```
PS C:\Users\raysm\vscode\chess\src> (Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned) ; (& c:\Users\raysm\vscode\chess\src\.venv\Scripts\Activate.ps1)
(.venv) PS C:\Users\raysm\vscode\chess\src> py .\wx_chess_central_show.py                                                         
 20260821_215143_145 Trace levels from properties file C:\Users\raysm\vscode\chess\wx_chess_central_show.properties
 20260821_215143_146 Creating Log File Name: C:\Users\raysm\vscode\chess\log\wx_chess_central_show_20260821_215143.sllog
 PGNGame Donald Byrne vs Robert James Fischer  1. Nf3 Nf6 ... 0-1
 
moves:
  Nf3 Nf6 c4 g6 Nc3 Bg7 d4 O-O Bf4 d5 Qb3
 dxc4 Qxc4 c6 e4 Nbd7 Rd1 Nb6 Qc5 Bg4 Bg5
 Na4 Qa3 Nxc3 bxc3 Nxe4 Bxe7 Qb6 Bc4 Nxc3
 Bc5 Rfe8+ Kf1 Be6 Bxb6 Bxc4+ Kg1 Ne2+ Kf1
 Nxd4+ Kg1 Ne2+ Kf1 Nc3+ Kg1 axb6 Qb4 Ra4
 Qxb6 Nxd1 h3 Rxa2 Kh2 Nxf2 Re1 Rxe1 Qd8+
 Bf8 Nxe1 Bd5 Nf3 Ne4 Qb8 b5 h4 h5 Ne5 Kg7
 Kg1 Bc5+ Kf1 Ng3+ Ke1 Bb4+ Kd1 Bb3+ Kc1
 Ne2+ Kb1 Nc3+ Kc1 Rc2# 0-1
 setup_display: game=PGNGame Donald Byrne vs Robert James Fischer  1. Nf3 Nf6 ... 0-1
 Creating own SpeakerControl
 set_moves: game=PGNGame Donald Byrne vs Robert James Fischer  1. Nf3 Nf6 ... 0-1 moves=None
 num_pair=42
 FEN: rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1

 
Begin Game   Donald Byrne vs. Robert James Fischer Third Rosenwald Trophy 1956.10.17
8: ♜  ♞  ♝  ♛  ♚  ♝  ♞  ♜ 
7: ♟  ♟  ♟  ♟  ♟  ♟  ♟  ♟ 
6: □  :  □  :  □  :  □  : 
5: :  □  :  □  :  □  :  □ 
4: □  :  □  :  □  :  □  : 
3: :  □  :  □  :  □  :  □ 
2: ♙  ♙  ♙  ♙  ♙  ♙  ♙  ♙ 
1: ♖  ♘  ♗  ♕  ♔  ♗  ♘  ♖ 
--------------------------
   a  b  c  d  e  f  g  h
 FEN: rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1

 ccs: cmd_goto_move(move_no =0, moved='white')
 cmd_goto_move: move_no=0, moved='white', move_index=0
 
Begin Game   Donald Byrne vs. Robert James Fischer Third Rosenwald Trophy 1956.10.17
8: ♜  ♞  ♝  ♛  ♚  ♝  ♞  ♜ 
7: ♟  ♟  ♟  ♟  ♟  ♟  ♟  ♟ 
6: □  :  □  :  □  :  □  : 
5: :  □  :  □  :  □  :  □ 
4: □  :  □  :  □  :  □  : 
3: :  □  :  □  :  □  :  □ 
2: ♙  ♙  ♙  ♙  ♙  ♙  ♙  ♙ 
1: ♖  ♘  ♗  ♕  ♔  ♗  ♘  ♖ 
--------------------------
   a  b  c  d  e  f  g  h
 FEN: rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1

 
Begin Game   Donald Byrne vs. Robert James Fischer Third Rosenwald Trophy 1956.10.17
8: ♜  ♞  ♝  ♛  ♚  ♝  ♞  ♜ 
7: ♟  ♟  ♟  ♟  ♟  ♟  ♟  ♟ 
6: □  :  □  :  □  :  □  : 
5: :  □  :  □  :  □  :  □ 
4: □  :  □  :  □  :  □  : 
3: :  □  :  □  :  □  :  □ 
2: ♙  ♙  ♙  ♙  ♙  ♙  ♙  ♙ 
1: ♖  ♘  ♗  ♕  ♔  ♗  ♘  ♖ 
--------------------------
   a  b  c  d  e  f  g  h
 FEN: rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1

 set_half_move:half_move=0, beginning  hm =0
     irow=0, icol=0, hm=0
 irow=0 icol=0
 DoSetGridCursor(irow=0, icol=0)
 20260821_215144_617 Trace levels from properties file C:\Users\raysm\vscode\chess\wx_chess_central_show.properties
 20260821_215144_618 Creating Log File Name: C:\Users\raysm\vscode\chess\log\wx_chess_central_show_20260821_215144.sllog
Process Process-1:
Traceback (most recent call last):
  File "C:\Users\Owner\AppData\Local\Programs\Python\Python313\Lib\site-packages\pyttsx4\__init__.py", line 20, in init
    eng = _activeEngines[driverName]
          ~~~~~~~~~~~~~~^^^^^^^^^^^^
  File "C:\Users\Owner\AppData\Local\Programs\Python\Python313\Lib\weakref.py", line 136, in __getitem__
    o = self.data[key]()
        ~~~~~~~~~^^^^^
KeyError: None

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "C:\Users\Owner\AppData\Local\Programs\Python\Python313\Lib\multiprocessing\process.py", line 313, in _bootstrap
    self.run()
    ~~~~~~~~^^
  File "C:\Users\Owner\AppData\Local\Programs\Python\Python313\Lib\multiprocessing\process.py", line 108, in run
    self._target(*self._args, **self._kwargs)
    ~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\Owner\AppData\Local\Programs\Python\Python313\Lib\site-packages\graphics_braille\pyttsx_proc.py", line 35, in pyt_proc_proc
    self.engine = pyttsxN.init()
                  ~~~~~~~~~~~~^^
  File "C:\Users\Owner\AppData\Local\Programs\Python\Python313\Lib\site-packages\pyttsx4\__init__.py", line 22, in init
    eng = Engine(driverName, debug)
  File "C:\Users\Owner\AppData\Local\Programs\Python\Python313\Lib\site-packages\pyttsx4\engine.py", line 30, in __init__
    self.proxy = driver.DriverProxy(weakref.proxy(self), driverName, debug)
                 ~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\Owner\AppData\Local\Programs\Python\Python313\Lib\site-packages\pyttsx4\driver.py", line 50, in __init__
    self._module = importlib.import_module(name)
                   ~~~~~~~~~~~~~~~~~~~~~~~^^^^^^
  File "C:\Users\Owner\AppData\Local\Programs\Python\Python313\Lib\importlib\__init__.py", line 88, in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
           ~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "<frozen importlib._bootstrap>", line 1387, in _gcd_import
  File "<frozen importlib._bootstrap>", line 1360, in _find_and_load
  File "<frozen importlib._bootstrap>", line 1331, in _find_and_load_unlocked
  File "<frozen importlib._bootstrap>", line 935, in _load_unlocked
  File "<frozen importlib._bootstrap_external>", line 1027, in exec_module
  File "<frozen importlib._bootstrap>", line 488, in _call_with_frames_removed
  File "C:\Users\Owner\AppData\Local\Programs\Python\Python313\Lib\site-packages\pyttsx4\drivers\sapi5.py", line 11, in <module>
    import pythoncom
  File "C:\Users\Owner\AppData\Local\Programs\Python\Python313\Lib\site-packages\pythoncom.py", line 2, in <module>
    import pywintypes
ModuleNotFoundError: No module named 'pywintypes'
onexit
 Program duration: 0.381 sec
Executing save_propfile
 Saving properties file  C:\Users\raysm\vscode\chess\wx_chess_central_show.properties  20260821_215144
 20260821_215144_765 Closing log file C:\Users\raysm\vscode\chess\log\wx_chess_central_show_20260821_215144.sllog

```
