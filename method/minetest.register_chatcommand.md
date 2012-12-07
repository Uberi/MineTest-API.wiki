minetest.register_chatcommand
=============================

Description
-----------

Register a chat command that executes upon `/command` being sent.

Syntax
------

    register_chatcommand([string](../type/string.html) cmd, [chatcommand](../type/chatcommand.html) chatcommand_definition)

Examples
--------

    minetest.register_chatcommand("test", {
    	params = "something",
    	description = "Set home location",
    	privs = {shout=true},
    	func = function(name, param)
    		minetest.chat_send_player(name, "Command received with param=" .. param)
    end})