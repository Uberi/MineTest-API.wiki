minetest.handle_node_drops
==========================

Description
-----------

drops: list of itemstrings

Handles drops from nodes after digging: Default action is to put them into digger's inventory

Can be overridden to get different functionality (eg. dropping items on ground)

Syntax
------

    handle_node_drops([position](../type/position.html) pos, [table](../type/table.html) drops, [ObjectRef](../type/ObjectRef.html) digger)

Examples
--------

    function minetest.handle_node_drops(pos, drops, digger)
    	-- Add dropped items to object's inventory
    	if digger:get_inventory() then
    		local _, dropped_item
    		for _, dropped_item in ipairs(drops) do
    			minetest.env:add_item(pos,dropped_item)
    		end
    	end
    end