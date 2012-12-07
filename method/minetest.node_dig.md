minetest.node_dig
=================

Description
-----------

Checks if node can be dug, puts item into inventory, removes node

Syntax
------

    node_dig([position](../type/position.html) pos, [Node](../type/Node.html) node, [ObjectRef](../type/ObjectRef.html) digger)

Examples
--------

    minetest.node_dig(originalpos, node, currentplayer)