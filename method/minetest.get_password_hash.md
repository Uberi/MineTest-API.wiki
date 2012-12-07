minetest.get_password_hash
==========================

Description
-----------

Convert a name-password pair to a password hash that minetest can use

Syntax
------

    get_password_hash([string](../type/string.html) name, [string](../type/string.html) raw_password)

Examples
--------

    print(minetest.get_password_hash("foobar", "secret password")