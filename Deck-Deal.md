
# `!deck deal <deck> [count=1] <targets>...`

Deals cards from the deck to one or several players. Each member
listed in `targets` will be DMed `count` cards from the top of the
draw pile (as though they had drawn with `!deck draw`), and all such
cards will be added to the discard pile.

By default, this command can only be used by administrators or deck
owners. A deck owner may choose to make this command available to all
members using `!deck freedeal`.
