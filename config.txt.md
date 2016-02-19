This file specifies how old files need to be before they are deleted.  The file is formatted as follows:

Line 1: How old a file needs to be before deletion.
Line 2: The units of time that the value of line 1 is measured in.  y = year(s), m = month(s), d = day(s), h = hour(s), m = minute(s), s = second(s)

_Example:_

    10
    d
In the example, "d" in line 2 indicates days is the unit, which means "10" in line 1 indicates 10 days.