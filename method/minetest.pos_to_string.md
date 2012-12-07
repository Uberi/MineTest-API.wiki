minetest.pos_to_string
======================

Description
-----------

Returns "(X,Y,Z)"

See also: [minetest.string_to_pos](minetest.string_to_pos.html)

Syntax
------

    [string](../type/string.html) pos_to_string([position](../type/position.html) pos)

Examples
--------

    print("player is currently at " .. minetest.pos_to_string(player:getpos()))