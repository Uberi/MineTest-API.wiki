minetest.get_pointed_thing_position
===================================

Description
-----------

Get position of a pointed_thing (that you can get from somewhere)

Syntax
------

    [position](../type/position.html) get_pointed_thing_position([pointed_thing](../type/pointed_thing.html) pointed_thing, [boolean](../type/boolean.html) above)

Examples
--------

    local pos = minetest.get_pointed_thing_position(pointed, true)