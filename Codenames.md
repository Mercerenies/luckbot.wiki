
# `!codenames [words]`

Generates a 5x5 grid intended for use in the [Codenames board
game](https://en.wikipedia.org/wiki/Codenames_(board_game)). Takes an
optional list of at least 25 words, separated by semicolons. If no
list is provided, a default list of roughly 500 common English words
is used.

The word list, if provided, should be a semicolon-separated list of at
least 25 words. Exactly 25 words will be sampled at random from this
list, without replacement, and then placed into each cell of the 5x5
grid. The cells will then be randomly colored as follows.
* 9 cells will be colored red
* 9 cells will be colored blue
* 1 cell will be colored black
* The remaining 6 cells will be colored gray

Two images will be posted, one with the colors intact and the other an
all-white version of the same grid.

This command is intended to be used via DM. The host of a Codenames
game can DM the bot to generate the Codenames board and then share the
all-white grid, keeping the true-color board hidden until the game is
over.
