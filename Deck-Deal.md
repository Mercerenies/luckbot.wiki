
# `!deck deal <deck> [face=facedown] [count=1] <targets>...`

Deals cards from the deck to one or several players. Each member
listed in `targets` will be DMed `count` cards from the top of the
draw pile (as though they had drawn with `!deck draw`), and all such
cards will be added to the discard pile.

By default, this command can only be used by administrators or deck
owners. A deck owner may choose to make this command available to all
members using `!deck freedeal`.

The `face` argument, if given, must be `faceup` or `facedown`. If it
is `facedown` (the default), then the cards are DMed to the members.
If it is `faceup`, then the cards are DMed to the members *and* posted
in the channel this command was issued in. The latter is especially
useful if issued in a DM. For instance, if Alice uses DMs to issue the
command

    !deck deal Example faceup 2 Bob Charlie

Then Bob and Charlie will be dealt 2 cards via DM, and Alice will be
informed of what cards Bob and Charlie got. This is useful if Alice is
the GM for a game, for instance.
