minetest.serialize
==================

Description
-----------

Convert a table containing tables, strings, numbers, booleans and nils into
string form readable by minetest.deserialize

Syntax
------

    [string](../type/string.html) serialize([table](../type/table.html) table)

Examples
--------

    serialize({foo='bar'})
    --returns 'return { ["foo"] = "bar" }'