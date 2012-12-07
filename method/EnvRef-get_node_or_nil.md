EnvRef:get_node_or_nil
======================

Description
-----------

Returns nil for unloaded area

Syntax
------

    [Node](../type/Node.html) get_node_or_nil([position](../type/position.html) pos)

Examples
--------

    local node = minetest.env:get_node_or_nil({x=0, y=0, z=0})