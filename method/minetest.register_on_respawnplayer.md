minetest.register_on_respawnplayer
==================================

Description
-----------

Called when player is to be respawned

Called _before_ repositioning of player occurs

return true in func to disable regular player placement

Syntax
------

    register_on_respawnplayer([function](../type/function.html) function([ObjectRef](../type/ObjectRef.html) player))

Examples
--------

    minetest.register_on_respawnplayer(function(player)
    	print(player:get_player_name() .. " respawned")
    end)