minetest.register_on_dignode
============================

Description
-----------

Called when a node has been dug.

Syntax
------

    register_on_dignode([function](../type/function.html) function([position](../type/position.html) pos, [Node](../type/Node.html) oldnode, [ObjectRef](../type/ObjectRef.html) digger))

Examples
--------

    minetest.register_on_dignode(function(pos, oldnode, digger)
    	print(digger:get_player_name() .. " dug " .. oldnode.name .. " at " .. minetest.pos_to_string(pos))
    end)