minetest.get_connected_players
==============================

Description
-----------

returns a list of ObjectRefs

Syntax
------

    [table](../type/table.html) get_connected_players()

Examples
--------

    for _,player in ipairs(minetest.get_connected_players()) do
    	local name = player:get_player_name()
    	minetest.chat_send_player(name, "Hello " .. name)
    end