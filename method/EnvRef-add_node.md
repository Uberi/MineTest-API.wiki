EnvRef:add_node
===============

Description
-----------

Set node at position (node = {name="foo", param1=0, param2=0})

alias: set_node(pos, node)

Syntax
------

    add_node([position](../type/position.html) pos, [Item](../type/Item.html) name)

Examples
--------

    minetest.env:add_node({x=0, y=0, z=0}, "default:mese')