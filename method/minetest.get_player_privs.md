minetest.get_player_privs
=========================

Description
-----------

Returns table {priv1=true,...}

Syntax
------

    [table](../type/table.html) get_player_privs([string](../type/string.html) name)

Examples
--------

    print(dump(minetest.get_player_privs("foobar")))