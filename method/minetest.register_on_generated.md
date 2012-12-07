minetest.register_on_generated
==============================

Description
-----------

Called after generating a piece of world. Modifying nodes inside the area is a bit faster than usually.

Syntax
------

    register_on_generated([function](../type/function.html) function([position](../type/position.html) minp, [position](../type/position.html) maxp, [integer](../type/integer.html) blockseed))

Examples
--------

    minetest.register_on_generated(function(minp, maxp, blockseed)
    	minetest.env:add_node(minp, {name="default:mese"})
    end)