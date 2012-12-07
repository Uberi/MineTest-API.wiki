minetest.register_on_chat_message
=================================

Description
-----------

Called always when a player says something

Syntax
------

    register_on_chat_message([function](../type/function.html) function([string](../type/string.html) name, [string](../type/string.html) message))

Examples
--------

    minetest.register_on_chat_message(function(name, message)
    	print(name .. " said: " .. message)
    end)