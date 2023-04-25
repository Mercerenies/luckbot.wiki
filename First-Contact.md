
# `!firstcontact [words]`

Generates a 5x5 grid intended for use in the First Contact board game.
Takes an optional list of at least 25 words, separated by semicolons.
If no list is provided, a default list of roughly 500 common English
words is used.

The word list, if provided, should be a semicolon-separated list of at
least 25 words. Exactly 25 words will be sampled at random from this
list, without replacement, and then placed into each cell of the 5x5
grid. The cells will then be randomly colored as follows.
* 4 cells will be colored red
* 5 cells will be colored blue
* 6 cell will be colored green
* The remaining 6 cells will be colored white

Two images will be posted, one with the colors intact and the other an
all-white version of the same grid.
