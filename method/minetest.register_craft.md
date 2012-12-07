minetest.register_craft
=======================

Description
-----------

Registers a new crafting recipe.

Syntax
------

    register_craft([craft_recipe](../type/craft_recipe.html) recipe)

Examples
--------

    minetest.register_craft({
    	output = "default:stone 2",
    	recipe = {
    		{"default:wood", "defaut:wood"},
    	}
    })