minetest.register_on_player_receive_fields
==========================================

Description
-----------

Called when a button is pressed in player's inventory form

Newest functions are called first

If function returns true, remaining functions are not called

Syntax
------

    register_on_player_receive_fields([function](../type/function.html) function([ObjectRef](../type/ObjectRef.html) player, [string](../type/string.html) formname, [table](../type/table.html) fields))

Examples
--------

    minetest.register_on_player_receive_fields(function(player, formname, fields)
    	print(player:get_player_name() .. " submitted form " .. formname .. " with fields " .. dump(fields))
    end)