minetest.register_tool
======================

Description
-----------

Inserted into - minetest.registered_items[name]

Syntax
------

    register_tool([string](../type/string.html) name, [Item](../type/Item.html) item_definition)

Examples
--------

    minetest.register_tool("some_mod:pogo_stick", {
    	description = "Pogo Stick",
    	inventory_image = "default_mese.png",
    	tool_capabilities = {
    		max_drop_level = 0,
    		groupcaps = {
    			cracky = {times={[2]=1.00, [3]=0.80}, uses=50, maxlevel=1}
    		}
    	},
    })