minetest.setting_get
====================

Description
-----------

Obtain a setting's value from configuration files.

Syntax
------

    [string](../type/string.html) setting_get([string](../type/string.html) name)

Examples
--------

    local speed = minetest.setting_get("time_speed")