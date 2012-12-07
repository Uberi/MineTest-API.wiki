EnvRef:get_timeofday
====================

Description
-----------

Returns 0...1; 0 = midnight, 0.5 = midday

Syntax
------

    [float](../type/float.html) get_timeofday()

Examples
--------

    print("The current day is " .. minetest.env:get_timeofday() * 100 .. "% complete")