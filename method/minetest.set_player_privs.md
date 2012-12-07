minetest.set_player_privs
=========================

Description
-----------

privs = {priv1=true,...}

Syntax
------

    set_player_privs([string](../type/string.html) name, [table](../type/table.html) privs)

Examples
--------

    minetest.set_player_privs("foobar", {interact=false, fly=true})