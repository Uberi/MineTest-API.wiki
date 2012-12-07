minetest.string_to_privs
========================

Description
-----------

Returns {priv1=true,...}

Syntax
------

    [table](../type/table.html) string_to_privs([string](../type/string.html) string)

Examples
--------

    local privs = minetest.string_to_privs("shout,interact,fly")