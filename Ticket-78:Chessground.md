This page collects information about Chessground and the changes that are necessary to  use in the future Chessground instead of chessboard.js.

Here is a first list of things to do:

* Configuration of Chessground is similar to chessboard.js, with some subtle differences
  * Size of div is not relevant, and has to be set programmatically. The default size seems to be 300px.
  * Pieces and board are set by using classes in the surrounding divs (it is ok to use the div itself).
* There are many features included automatically, that can be used: marking with circles and arrows, ...
* The whole drag and drop functionality is already done, and there are some examples available, how to support chess rules by using `chess.js` and configuration parameter `movable`.