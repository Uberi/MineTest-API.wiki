EnvRef:set_node
===============

Description
-----------

Set node at position (node = {name="foo", param1=0, param2=0})

alias: add_node(pos, node)

Syntax
------

    set_node([position](../type/position.html) pos, [string](../type/string.html) name)

Examples
--------

    minetest.env:set_node({x=0, y=0, z=0}, "default:mese')