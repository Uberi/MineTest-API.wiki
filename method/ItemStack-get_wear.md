ItemStack:get_wear
==================

Description
-----------

returns tool wear (0-65535), 0 for non-tools

Syntax
------

    [integer](../type/integer.html) get_wear()

Examples
--------

    print("The tool is " .. stack:get_wear() / 655.35 .. "% used up")