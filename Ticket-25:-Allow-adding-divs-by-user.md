See https://github.com/mliebelt/PgnViewerJS/issues/25 for details. The base idea is the following:

* Change the API from `pgnView = function(boardId, configuration)` to something like `pgnView = function({ "board": boardId, "moves": moveID}, configuration)` or allow to use that as variant.
* Render then the usual HTML, but remove the parts that are given in the call, and use instead those divs provided there.

I see the following steps that should be done then:

1. Allow the variation in the API: boardID or map of divIDs
1. Ensure that the divs that are given by the user are removed from the generated UI.
1. Ensure that the given divs are remembered instead. (Current code is pretty ugly here, has to be changed.)