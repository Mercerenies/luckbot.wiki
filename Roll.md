
# `!roll [die] [name]`

Rolls some number of dice and outputs the result with the member's
name. If `die` is not provided, it defaults to `1d6`. If `name` is not
provided, it defaults to the member issuing the command. If `name` is
provided, it must be the name of a member of the current Discord server.

The `die` argument specifies how to roll the dice and how many to
roll, using a domain-specific language based on notation often used in
roleplaying games. The full EBNF grammar for the language can be found
below. Note that `die` follows the usual command parsing rules. Hence,
if you want to include spaces in your `die`, you'll need to enclose it
in double quotes.

## Syntax

All die commands produce either a string or a number. The simplest
commands are literal strings or literal numbers, which roll zero dice
and produce a constant result. For example

    !roll 10
    !roll 'Luckbot'

The first will always produce the number 10, and the second will
always produce the string `Luckbot`.

The next simplest type of die is a numerical die. In full generality,
a numerical die is written as `NdM`, where `N` is the number of dice
to roll, `d` is a literal "d", and `M` is the number of faces on each
die. Both arguments may be omitted; `N` defaults to one and `M` defaults to 6

    !roll d
    !roll 1d
    !roll d6
    !roll 1d6
    !roll 10d4

The first four are identical and roll one six-sided die each. The last
example rolls ten four-sided dice. When multiple dice are rolled, the
results are summed together.

As a convenience, the `M` argument may be passed as a literal `f` to
indicate a two-sided die whose faces are positive and negative one, so

    !roll 3df

Rolls three dice, each of which produces `-1` or `1` as a result, and
sums the values.

Additionally, there are several named dice, which work like ordinary
numerical dice but have images associated with them. A full list of
the named dice available can be acquired with `!listdice`.

    !roll d6_basic
    !roll d8_fireglow

Likewise, we may have a choice die, which chooses between several
string arguments. Choice dice are written as `Nd[A,B,C]`, where `N` is
the number of dice and `A`, `B`, `C` are the options to show on the
faces. Once again, `N` may be omitted and defaults to one.

    !roll d[One,Two,Three]
    !roll 4d[One,Two]

The first rolls one die, whose faces read "One", "Two", and "Three".
The second rolls four dice, each of which have two faces, and
concatenates the results.

Any expression (dice or otherwise) can be modified with an adverb,
which repeats the expression several times and performs an operation
over the result. The two adverbs are `!` (maximum) and `?` (minimum).
On numbers the natural ordering is used, and on strings lexicographic
ordering is used.

    !roll 2!d6
    !roll 3?d20

The first rolls two six-sided dice and returns the larger of the
values. The second rolls three twenty-sided dice and returns the
smallest of the values.

Finally, terms may be added and subtracted using the usual arithmetic
rules. Numbers are added and subtracted as usual. If either argument
is a string, the two strings are concatenated (both `+` and `-` behave
the same when applied to strings).

    !roll d6+d4

The above command rolls a six-sided die and a four-sided die and adds
the results together.

Expressions may also be parenthesized to control operator precedence

    !roll d6-(d4+1)

## EBNF

Full EBNF for the `die` argument:

    grammar = datum ;
    datum = term , { sign , term }
    term = "(" , datum , ")"
         | modified_term
         | string_literal
         | choice_die
         | die
         | number

    modified_term = number , modifier , term
    string_literal = "'" , { ?characters? } , "'"
    choice_die = [ number ] , ( "d" | "D" ) , "[" , [ ?characters? , { "," , ?characters? } ] , "]"
    die = [ number ] , ( "d" | "D" ) , ( "f" | "F" | number )

    modifier = "!" | "?"
    sign = "+" | "-"
    number = { "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9" }
