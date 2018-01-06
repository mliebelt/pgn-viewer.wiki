This page collects information about Chessground and the changes that are necessary to  use in the future Chessground instead of chessboard.js.

# Advantages

* Minified version is only 30 KB
* No dependency to any other library (but will use `chess.js` for logic).
* Excellent support by the community, very active.

# TODOs

Here is a first list of things to do:

* Configuration of Chessground is similar to chessboard.js, with some subtle differences
  * Size of div is not relevant, and has to be set programmatically. The default size seems to be 300px.
  * Pieces and board are set by using classes in the surrounding divs (it is ok to use the div itself).
* There are many features included automatically, that can be used: marking with circles and arrows, ...
* The whole drag and drop functionality is already done, and there are some examples available, how to support chess rules by using `chess.js` and configuration parameter `movable`.
* Chessground has no dependency at all, so there is a chance to get rid of jQuery all together.

## Configuration

The files `api.ts`, `config.ts` and `state.ts` show how to use the board. Additional with the examples, it should be easy to find for each current functionality a replacement. Edit mode will be a little bit more difficult, but doable.

## jQuery

This came from `chessboard.js`, and I have used some functionality in it.
* `pgn.js`
  * `$.ajax`: to read PGN data from file / URL. (see https://www.w3schools.com/xml/ajax_intro.asp as introduction, and easy to use example)
  * `$.each`: to iterate over an array. (Found an implementation in i18n, that could be used here as well as replacement)
* `pgnv.js`
  * `$.each` as above
  * `$.isEmptyObject`: Could be replaced easily
  * `$.i18n`: Should come from the same library, and should be usable without that.
  * `$('script[src*=pgnvjs]')`: Complex query to find the location of the library.
  * lookup of objects with ID: replace by `document.getElementById`
  * A lot in the `pgnEdit` part: comments, NAGs, adding / removing classes, ... All could be done, but is work to do.
* `jquery.multiselect.js` Used for the NAGs, could be replaced.
* `jquery.timer.js` For the playing animation. Could be adapted to have no dependency to jQuery at all.
* `jquery.visible.js`, `jquery.hotkeys.js` Not used any more.