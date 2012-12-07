minetest.register_alias
=======================

Description
-----------

Registers an alias - a string that becomes equivalent to the string it is aliased to.

Syntax
------

    register_alias([string](../type/string.html) name, [string](../type/string.html) convert_to)

Examples
--------

    minetest.register_alias("foo", "default:stone")