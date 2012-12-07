EnvRef:get_node
===============

Description
-----------

Returns {name="ignore", ...} for unloaded area

Syntax
------

    [Node](../type/Node.html) get_node([position](../type/position.html) pos)

Examples
--------

    local node = minetest.env:get_node({x=0, y=0, z=0})