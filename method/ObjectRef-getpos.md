ObjectRef:getpos
================

Description
-----------

returns {x=num, y=num, z=num}

Syntax
------

    [position](../type/position.html) getpos()

Examples
--------

    print("The object is located at " .. minetest.pos_to_string(object:getpos()))