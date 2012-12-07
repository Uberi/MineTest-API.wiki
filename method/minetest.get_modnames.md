minetest.get_modnames
=====================

Description
-----------

Return a list of installed mods, sorted alphabetically

Syntax
------

    [table](../type/table.html) get_modnames()

Examples
--------

    local modnames = minetest.get_modnames()
    for i, mod in ipairs(modnames) do
    	print("[Mod] " .. mod)
    end