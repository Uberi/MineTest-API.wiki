minetest.setting_get_pos
========================

Description
-----------

Obtain a position setting's value from configuration files.

Syntax
------

    [position](../type/position.html) setting_get_pos([string](../type/string.html) name)

Examples
--------

    local spawnpoint = minetest.setting_get("static_spawnpoint")