EnvRef:find_node_near
=====================

Description
-----------

nodenames: eg. {"ignore", "group:tree"} or "default:dirt"

Syntax
------

    [position](../type/position.html) find_node_near([position](../type/position.html) pos, [integer](../type/integer.html) radius, [table](../type/table.html) nodenames)

Examples
--------

    local pos = minetest.env:find_node_near({x=0, y=0, z=0}, 20, {"default:mese", "default:steelblock"})