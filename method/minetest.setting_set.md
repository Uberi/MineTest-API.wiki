minetest.setting_set
====================

Description
-----------

Set a setting's value in configuration files.

Syntax
------

    setting_set([string](../type/string.html) name, [string](../type/string.html) value)

Examples
--------

Example 1:

    minetest.setting_set("default_privs", "shout")

Example 2:

    minetest.setting_set("fast_move", true)