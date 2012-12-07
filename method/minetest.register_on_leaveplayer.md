minetest.register_on_leaveplayer
================================

Description
-----------

Called when a player leaves the game

Syntax
------

    register_on_leaveplayer([function](../type/function.html) function([ObjectRef](../type/ObjectRef.html) player))

Examples
--------

    minetest.register_on_leaveplayer(function(player)
    	print(player:get_player_name() .. " left the game.")
    end)