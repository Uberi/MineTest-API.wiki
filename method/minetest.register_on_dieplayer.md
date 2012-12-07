minetest.register_on_dieplayer
==============================

Description
-----------

Called when a player dies

Make sure to return true when respawning a player or it will not reposition.

Syntax
------

    register_on_dieplayer([function](../type/function.html) function([ObjectRef](../type/ObjectRef.html) player))

Examples
--------

    minetest.register_on_dieplayer(function(player)
    	print(player:get_player_name() .. " died")
    end)