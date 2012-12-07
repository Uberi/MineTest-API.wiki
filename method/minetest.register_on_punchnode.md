minetest.register_on_punchnode
==============================

Description
-----------

Called when a node is punched

Syntax
------

    register_on_punchnode([function](../type/function.html) function([position](../type/position.html) pos, [Node](../type/Node.html) node, [ObjectRef](../type/ObjectRef.html) puncher))

Examples
--------

    minetest.register_on_punchnode(function(pos, node, puncher)
    	print(puncher:get_player_name() .. " punched " .. node.name .. " at " .. minetest.pos_to_string(pos))
    end)