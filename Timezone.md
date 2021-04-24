
# `!timezone <time> <from-zone> to <to-zone>`

Converts a time from one time zone to another.

The `time` argument shall be a string matching the following regular
expression.

    (\d+)(:(\d+))? ?(am|pm|AM|PM)?

That is, hours, followed optionally by minutes, followed optionally by
either AM or PM. All of the following are valid times.

    3
    11 pm
    12pm
    1:30
    3:45 AM
    3:45AM

The `from-zone` and `to-zone` shall be three- or four- character
abbreviations for timezones (such as CST or UTC). The list of
recognized timezones is available in
[timezone1.txt](https://github.com/Mercerenies/luckbot/blob/master/timezone1.txt).
The time will be converted to the specified timezone.

Examples:

    !timezone 3am UTC to EST
    !timezone 6:30 EST to CST
