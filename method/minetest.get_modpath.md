minetest.get_modpath
====================

Description
-----------

eg. "/home/user/.minetest/usermods/modname"

Syntax
------

    [string](../type/string.html) get_modpath([string](../type/string.html) mod)

Examples
--------

    minetest.log("action", "[MOD]"..minetest.get_current_modname().." -- loaded from "..minetest.get_modpath(minetest.get_current_modname()))