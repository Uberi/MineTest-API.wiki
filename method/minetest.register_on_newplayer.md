minetest.register_on_newplayer
==============================

Description
-----------

Called after a new player has been created

Syntax
------

    register_on_newplayer([function](../type/function.html) function([ObjectRef](../type/ObjectRef.html) player))

Examples
--------

    minetest.register_on_newplayer(function(player)
    	minetest.chat_send_player("Welcome, " .. player:get_player_name())
    end)