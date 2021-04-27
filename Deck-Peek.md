
# `!deck peek <deck> [position=1]`

Peeks at the given card in the draw pile of the deck. The position is
1-indexed from the top of the deck, so `!deck peek <deck> 1` peeks at
the top card. This command never modifies the deck and only observes
it.

You may use `!deck count <deck>` to figure out how many cards are in a
given draw pile. This is the upper limit for the `position` argument.
