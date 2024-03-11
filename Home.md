
# Luckbot

This is the official guide for Luckbot, detailing command usage and
any other hiccups one might encounter.

Note that this guide is primarily targeted at folks on the Discord
Games server. As of right now, I am *not* providing hosting for this
bot for arbitrary servers. Although, if you like the features, Luckbot
is open source so you're free to host it yourself.

## All Commands

*Note: Commands with (!!) at the end can only be used by members with
the "Administrator" permission. Commands with (!) at the end can only
be used by administrators or members authorized by administrators.*

### Administrative

* [[assignlinkrole|Link-Role]] (!!)
* [[playing|Playing]] (!!)
* [[timezone|Timezone]]
* [[whois|Who-Is]]

### Discord Fun

* [[ducksay|Duck-Say]]
* [[genchar|Gen-Character]]
* [[genitem|Gen-Item]]
* [[votes|Votes]]

### Gaming Utilities

* [[codenames|Codenames]]
* [[firstcontact|First-Contact]]
* [[grid|Grid]]
* [[spyfall|Spyfall]]

### Luck-Based Commands

* [[choose|Choose]]
* [[roll|Roll]]
* [[listdice|List-Dice]]
* [[volunteer|Volunteer]]

### Role Management

*Note: Aside from `role manage`, all of these commands can only be
applied to managed roles. To set up a role as managed, ask a server
administrator to invoke `role manage` on it.*

* [[role manage|Role-Manage]] (!!)
* [[role unmanage|Role-Unmanage]] (!!)
* [[role owner add|Role-Owner-Add]] (!)
* [[role owner remove|Role-Owner-Remove]] (!)
* [[role owner list|Role-Owner-List]]
* [[role add|Role-Add]] (!)
* [[role remove|Role-Remove]] (!)
* [[role voluntary|Role-Voluntary]] (!)
* [[role volunteer|Role-Volunteer]]
* [[role unvolunteer|Role-Unvolunteer]]

### Deck Management

A deck consists of a draw pile and a discard pile. Players may draw
cards from the draw pile, which are displayed and then deposited into
the discard pile. A deck can be configured to automatically reshuffle
the discard pile if the draw pile is exhausted (`!deck autoreplenish
<deck> true`).

* [[deck new|Deck-New]] (!!)
* [[deck delete|Deck-Delete]] (!!)
* [[deck list|Deck-List]] (!!)
* [[deck setlimit|Deck-Set-Limit]] (!!)
* [[deck show|Deck-Show]] (!)
* [[deck shuffle|Deck-Shuffle]] (!)
* [[deck replenish|Deck-Replenish]] (!)
* [[deck autoreplenish|Deck-Autoreplenish]] (!)
* [[deck freedeal|Deck-Free-Deal]] (!)
* [[deck template load|Deck-Template-Load]] (!)
* [[deck template list|Deck-Template-List]]
* [[deck add|Deck-Add]] (!)
* [[deck addmany|Deck-Add-Many]] (!)
* [[deck remove|Deck-Remove]] (!)
* [[deck removeall|Deck-Remove-All]] (!)
* [[deck clear|Deck-Clear]] (!)
* [[deck draw|Deck-Draw]]
* [[deck deal|Deck-Deal]]
* [[deck peek|Deck-Peek]]
* [[deck count|Deck-Count]]
* [[deck owner add|Deck-Owner-Add]] (!)
* [[deck owner remove|Deck-Owner-Remove]] (!)
* [[deck owner list|Deck-Owner-List]]

### Miscellaneous

* [[help|Help]]
