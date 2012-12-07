minetest.register_on_placenode
==============================

Description
-----------

Called when a node has been placed

Syntax
------

    register_on_placenode([function](../type/function.html) function([position](../type/position.html) pos, [Node](../type/Node.html) newnode, [ObjectRef](../type/ObjectRef.html) placer, [Node](../type/Node.html) oldnode))

Examples
--------

    minetest.register_on_placenode(function(pos, node, placer)
    	print(placer:get_player_name() .. " placed " .. node.name .. " at " .. minetest.pos_to_string(pos))
    end)