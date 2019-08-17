See the ticket [#97](https://github.com/mliebelt/PgnViewerJS/issues/97) for the original request.

# Context

* PGN spec says: Commentary can be everywhere outside of one token. That is a bold statement.
* There is also the line end comment, which is not done here.

## Examples for regular comments
`
* `{c1} 1. {c2} e4 {c3} + {c4} ! {c5} $47 {c6}`
* `1 {c1}.{c2} e4# {c3}`
* `1. {c1} d4! {c2}`
* `1. d4 {c1} ! {c2} $17`: This is unclear, if it is allowed to have a comment in between.

I found that from the 6 symbols !,!!,?,??,?!,!? only one is allowed per move. See [spec chapter 8](http://www.saremba.de/chessgml/standards/pgn/pgn-complete.htm#c8.2.3) for details.