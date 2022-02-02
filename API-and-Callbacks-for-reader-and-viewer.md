# Overview

There are many tickets that touch the topic of the API. Here is an (incomplete) list for some details:

* [#175](/mliebelt/PGNViewerJS/issues/175): Definition of useful external API
* [#266](/mliebelt/PGNViewerJS/issues/266): How to get current move? How to get current board?
* [#176](/mliebelt/PGNViewerJS/issues/176): Allow notification to PgnViewerJS

and many more. What is the problem?

By using the base API, it is not at all obvious how to use it programmatically besides constructing a board, viewer or editor. The API currently provided may help in implementing additional functionality, but not in just using the viewer as a library, that provides a useful API that can be used directly.

## Steps to do

* Collect the most basic API that should be available.
* Do that for the reader (first) and the viewer (second).
* The reader could then be used inside node.js, and play e.g. through PGN, and asking the reader any time necessary information. So others could use the reader alone, to construct a new viewer **without any change necessary**.
* Compare the future API with the current one, and define how to come from current to future.
* Define events that are reasonable to be interested in.
* Define for those callback possibilities, that can be used by the user.

**TO BE CONTINUED**