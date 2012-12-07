minetest.get_craft_result
=========================

Description
-----------

returns output, decremented_input

Syntax
------

    [ItemStack](../type/ItemStack.html), [integer](../type/integer.html) get_craft_result([ItemStack](../type/ItemStack.html) input)

Examples
--------

    local src = inv:get_list("src")
    cooked, decremented_input = minetest.get_craft_result({method = "cooking", width = 1, items = srclist})