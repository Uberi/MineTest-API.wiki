minetest.register_abm
=====================

Description
-----------

Registers a new ABM.

Syntax
------

    register_abm([abm](../type/abm.html) abm_definition)

Examples
--------

    minetest.register_abm({
    	nodenames = {"default:lava_flowing"},
    	interval = 5,
    	chance = 1,
    	action = function(pos, node, active_object_count, active_object_count_wider)
    		minetest.env:add_node(pos, {name="default:cobble"})
    	end
    })