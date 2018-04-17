These are the ideas to tickets #2 and #92

What are the things that have to be changed for that functionality:

* A kind of view mode, but with editing functionality (only pre-defined moves)
* Only show already guessed moves, hide the not-guessed ones
* Have some additional text displayed as initial question / question per move / feedback to the guesser
* Possibility to get help

There is no supporting format in PGN for guessing a move, but we may use comments to get something similar.

The change to the UI would be the following:

* Add to the view buttons a "?" button to get help.
* Add a text line below / above the buttons to allow feedback to the player.

Change in algorithm:

* Don't allow `nextMove` / `lastMove` below the point the player has already guessed the moves.
* React on each played move by
  * displaying that the move was wrong (something like "not the best move, try another one") and taking the move back.
  * giving applause to the move
* React on the last move to play, that the solution was found (something like "you found the solution for the puzzle").
* The feedback given has to be internationalized, and may be an additional parameter of the configuration.
* The PGN given are only the valid moves, no variations allowed.
* There has to be set an initial position, from where to start the puzzle.
