minetest.register_craftitem
===========================

Description
-----------

Inserted into - minetest.registered_items[name]

Syntax
------

    register_craftitem([string](../type/string.html) name, [Item](../type/Item.html) item_definition)

Examples
--------

    minetest.register_craftitem("default:test", {
    	inventory_image = "default_cobble.png",
    	description = "Test",
    	on_use = function(itemstack, user, pointed_thing)
    		print("You used the test item!")
    	end
    })