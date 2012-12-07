minetest.dir_to_facedir
=======================

Description
-----------

Convert a vector to a facedir value, used in param2 for paramtype2="facedir"

Syntax
------

    [facedir](../type/facedir.html) dir_to_facedir([vector](../type/view/name/vector.html) dir)

Examples
--------

    facedir = minetest.dir_to_facedir({x=0,y=0,z=1})