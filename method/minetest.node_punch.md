minetest.node_punch
===================

Description
-----------

Calls functions registered by minetest.register_on_punchnode()

Syntax
------

    node_punch([position](../type/position.html) pos, [Node](../type/Node.html) node, [ObjectRef](../type/ObjectRef.html) puncher)

Examples
--------

    minetest.node_punch(originalpos, node, currentplayer)