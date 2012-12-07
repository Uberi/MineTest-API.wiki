minetest.register_on_joinplayer
===============================

Description
-----------

Called when a player joins the game

Syntax
------

    register_on_joinplayer([function](../type/function.html) function([ObjectRef](../type/ObjectRef.html) player))

Examples
--------

    minetest.register_on_joinplayer(function(player)
    	local name = player:get_player_name()
    	minetest.chat_send_player(name, "Hello, " .. name .. "!")
    end)