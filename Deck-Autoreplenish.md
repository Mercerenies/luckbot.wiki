
# `!deck autoreplenish <deck> <true/false>`

Sets whether or not the deck should auto-replenish (default `false`).
If this is true, then whenever a player tries to draw or deal cards
and there are no cards left in the draw pile, the discard pile will be
taken, shuffled, and placed in the draw pile in a random order. If
this is false and a player tries to draw from an empty deck, an error
will be shown.

Note that player draws and deals always happen a single card at a
time. For example, if there is one card left in the draw pile and a
player draws two cards, they will first draw the remaining card and
*then* the deck will auto-replenish to give them a second card.

This command is usable by admins and deck owners only.
