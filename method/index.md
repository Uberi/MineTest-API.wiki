[Minetest API](../index.html)

* [Getting Started](../intro.html)
* [Methods](index.html)
* [Types](../type/index.html)
* [Paths](../paths.html)
* [Naming](../naming.html)
* [Registry](../registry.html)
* [Nodes](../nodes.html)
* [Items](../items.html)
* [Formspec](../formspec.html)

Methods
=======

* [minetest.after](minetest.after.html) - Call function after time seconds, param is optional; to pass multiple parameters, pass a table.
* [minetest.auth_reload](minetest.auth_reload.html) - This calls the authentication handler. Can also be accessed with the chatcommand /auth_reload
* [minetest.ban_player](minetest.ban_player.html) - Ban a player.
* [minetest.chat_send_all](minetest.chat_send_all.html) - Send a chat message to all players.
* [minetest.chat_send_player](minetest.chat_send_player.html) - Send a chat message to a specific player.
* [minetest.check_player_privs](minetest.check_player_privs.html) - privs is a table {priv1=true,...} returns bool, missing_privs
* [minetest.create_detached_inventory](minetest.create_detached_inventory.html) - returns InvRef
* [minetest.debug](minetest.debug.html) - Always printed to stderr and logfile (print() is redirected here)
* [minetest.deserialize](minetest.deserialize.html) - Convert a table containing tables, strings, numbers, booleans and nils into string form readable by minetest.deserialize
* [minetest.dir_to_facedir](minetest.dir_to_facedir.html) - Convert a vector to a facedir value, used in param2 for paramtype2="facedir"
* [minetest.dir_to_wallmounted](minetest.dir_to_wallmounted.html) - Convert a vector to a wallmounted value, used for paramtype2="wallmounted"
* [minetest.get_ban_description](minetest.get_ban_description.html) - Gets the text explaining why a player was banned.
* [minetest.get_ban_list](minetest.get_ban_list.html) - returns ban list (same as minetest.get_ban_description(""))
* [minetest.get_connected_players](minetest.get_connected_players.html) - returns a list of ObjectRefs
* [minetest.get_craft_recipe](minetest.get_craft_recipe.html) - output is a node or item type such as 'default:torch' input.method = 'normal' or 'cooking' or 'fuel' input.width = for example 3 input.items = for example { stack 1, stack 2, stack 3, stack 4, stack 5, stack 6, stack 7, stack 8, stack 9 } input.items = nil if no recipe found
* [minetest.get_craft_result](minetest.get_craft_result.html) - returns output, decremented_input
* [minetest.get_current_modname](minetest.get_current_modname.html) - Gets the current mod name.
* [minetest.get_inventory](minetest.get_inventory.html) - Gets an InvRef to access inventory methods.
* [minetest.get_item_group](minetest.get_item_group.html) - Get rating of a group of an item. (0 = not in group)
* [minetest.get_modnames](minetest.get_modnames.html) - Return a list of installed mods, sorted alphabetically
* [minetest.get_modpath](minetest.get_modpath.html) - eg. "/home/user/.minetest/usermods/modname"
* [minetest.get_node_drops](minetest.get_node_drops.html) - Returns list of item names.
* [minetest.get_password_hash](minetest.get_password_hash.html) - Convert a name-password pair to a password hash that minetest can use
* [minetest.get_player_privs](minetest.get_player_privs.html) - Returns table {priv1=true,...}
* [minetest.get_pointed_thing_position](minetest.get_pointed_thing_position.html) - Get position of a pointed_thing (that you can get from somewhere)
* [minetest.get_server_status](minetest.get_server_status.html) - Get server status string
* [minetest.get_worldpath](minetest.get_worldpath.html) - Useful for storing custom data
* [minetest.handle_node_drops](minetest.handle_node_drops.html) - drops: list of itemstrings Handles drops from nodes after digging: Default action is to put them into digger's inventory Can be overridden to get different functionality (eg. dropping items on ground)
* [minetest.hash_node_position](minetest.hash_node_position.html) - Returns 48-bit integer
* [minetest.inventorycube](minetest.inventorycube.html) - Returns a string for making an image of a cube (useful as an item image)
* [minetest.is_singleplayer](minetest.is_singleplayer.html) - 
* [minetest.item_drop](minetest.item_drop.html) - Drop the item
* [minetest.item_eat](minetest.item_eat.html) - Eat the item. replace_with_item can be nil.
* [minetest.item_place](minetest.item_place.html) - Use item_place_node() or item_place_object() based on what the item is.
* [minetest.item_place_node](minetest.item_place_node.html) - Place item as a node
* [minetest.item_place_object](minetest.item_place_object.html) - Place item as-is
* [minetest.log](minetest.log.html) - loglevel one of "error", "action", "info", "verbose", if line is nil then line=loglevel
* [minetest.node_dig](minetest.node_dig.html) - Checks if node can be dug, puts item into inventory, removes node Calls functions registered by minetest.registered_on_dignodes()
* [minetest.node_punch](minetest.node_punch.html) - Calls functions registered by minetest.register_on_punchnode()
* [minetest.notify_authentication_modified](minetest.notify_authentication_modified.html) - Should be called by the authentication handler if privileges change. To report everybody, set name=nil.
* [minetest.pos_to_string](minetest.pos_to_string.html) - Retuns "(X,Y,Z)"
* [minetest.privs_to_string](minetest.privs_to_string.html) - Returns "priv1,priv2,..."
* [minetest.register_abm](minetest.register_abm.html) - 
* [minetest.register_alias](minetest.register_alias.html) - 
* [minetest.register_authentication_handler](minetest.register_authentication_handler.html) - See minetest.builtin_auth_handler in builtin.lua for reference
* [minetest.register_chatcommand](minetest.register_chatcommand.html) - 
* [minetest.register_craft](minetest.register_craft.html) - 
* [minetest.register_craftitem](minetest.register_craftitem.html) - Inserted into - minetest.registered_items[name]
* [minetest.register_entity](minetest.register_entity.html) - Inserted into - minetest.registered_entities[name]
* [minetest.register_globalstep](minetest.register_globalstep.html) - Called every server step, usually interval of 0.05s
* [minetest.register_node](minetest.register_node.html) - Inserted into - minetest.registered_items[name] Inserted into - minetest.registered_nodes[name]
* [minetest.register_on_chat_message](minetest.register_on_chat_message.html) - Called always when a player says something
* [minetest.register_on_dieplayer](minetest.register_on_dieplayer.html) - Called when a player dies
* [minetest.register_on_dignode](minetest.register_on_dignode.html) - Called when a node has been dug.
* [minetest.register_on_generated](minetest.register_on_generated.html) - Called after generating a piece of world. Modifying nodes inside the area is a bit faster than usually.
* [minetest.register_on_joinplayer](minetest.register_on_joinplayer.html) - Called when a player joins the game
* [minetest.register_on_leaveplayer](minetest.register_on_leaveplayer.html) - Called when a player leaves the game
* [minetest.register_on_newplayer](minetest.register_on_newplayer.html) - Called after a new player has been created
* [minetest.register_on_placenode](minetest.register_on_placenode.html) - Called when a node has been placed
* [minetest.register_on_player_receive_fields](minetest.register_on_player_receive_fields.html) - Called when a button is pressed in player's inventory form Newest functions are called first If function returns true, remaining functions are not called
* [minetest.register_on_punchnode](minetest.register_on_punchnode.html) - Called when a node is punched
* [minetest.register_on_respawnplayer](minetest.register_on_respawnplayer.html) - Called when player is to be respawned Called _before_ repositioning of player occurs return true in func to disable regular player placement
* [minetest.register_privilege](minetest.register_privilege.html) - definition: "description text" definition: { description = "description text", give_to_singleplayer = boolean, -- default: true }
* [minetest.register_tool](minetest.register_tool.html) - Inserted into - minetest.registered_items[name]
* [minetest.request_shutdown](minetest.request_shutdown.html) - request for server shutdown
* [minetest.rollback_get_last_node_actor](minetest.rollback_get_last_node_actor.html) - Find who has done something to a node, or near a node Returns actor, p, seconds actor: "player:", also "liquid".
* [minetest.rollback_revert_actions_by](minetest.rollback_revert_actions_by.html) - Revert latest actions of someone actor: "player:", also "liquid".
* [minetest.serialize](minetest.serialize.html) - Convert a table containing tables, strings, numbers, booleans and nils into string form readable by minetest.deserialize
* [minetest.setting_get](minetest.setting_get.html) - 
* [minetest.setting_getbool](minetest.setting_getbool.html) - 
* [minetest.setting_get_pos](minetest.setting_get_pos.html) - 
* [minetest.setting_set](minetest.setting_set.html) - 
* [minetest.set_player_password](minetest.set_player_password.html) - 
* [minetest.set_player_privs](minetest.set_player_privs.html) - privs = {priv1=true,...}
* [minetest.sound_play](minetest.sound_play.html) - spec = SimpleSoundSpec parameters = sound parameter table
* [minetest.sound_stop](minetest.sound_stop.html) - 
* [minetest.string_to_pos](minetest.string_to_pos.html) - 
* [minetest.string_to_privs](minetest.string_to_privs.html) - Returns {priv1=true,...}
* [minetest.unban_player_or_ip](minetest.unban_player_or_ip.html) - unban player or IP address

EnvRef
------

Basically ServerEnvironment and ServerMap combined. Can be gotten via `minetest.env`

* [EnvRef:add_entity](EnvRef-add_entity.html) - Spawn Lua-defined entity at position Returns ObjectRef, or nil if failed
* [EnvRef:add_item](EnvRef-add_item.html) - Spawn item Returns ObjectRef, or nil if failed
* [EnvRef:add_node](EnvRef-add_node.html) - Set node at position (node = {name="foo", param1=0, param2=0}) alias: set_node(pos, node)
* [EnvRef:clear_objects](EnvRef-clear_objects.html) - clear all objects in the environments 
* [EnvRef:dig_node](EnvRef-dig_node.html) - Dig node with the same effects that a player would cause
* [EnvRef:find_nodes_in_area](EnvRef-find_nodes_in_area.html) - nodenames: eg. {"ignore", "group:tree"} or "default:dirt"
* [EnvRef:find_node_near](EnvRef-find_node_near.html) - nodenames: eg. {"ignore", "group:tree"} or "default:dirt"
* [EnvRef:get_meta](EnvRef-get_meta.html) - Get a NodeMetaRef at that position
* [EnvRef:get_node](EnvRef-get_node.html) - Returns {name="ignore", ...} for unloaded area
* [EnvRef:get_node_light](EnvRef-get_node_light.html) - timeofday: nil = current time, 0 = night, 0.5 = day
* [EnvRef:get_node_or_nil](EnvRef-get_node_or_nil.html) - Returns nil for unloaded area
* [EnvRef:get_node_timer](EnvRef-get_node_timer.html) - Get NodeTimerRef
* [EnvRef:get_objects_inside_radius](EnvRef-get_objects_inside_radius.html) - 
* [EnvRef:get_perlin](EnvRef-get_perlin.html) - Return world-specific perlin noise (int(worldseed)+seeddiff)
* [EnvRef:get_player_by_name](EnvRef-get_player_by_name.html) - Get an ObjectRef to a player
* [EnvRef:get_timeofday](EnvRef-get_timeofday.html) - Returns 0...1; 0 = midnight, 0.5 = midday
* [EnvRef:place_node](EnvRef-place_node.html) - Place node with the same effects that a player would cause
* [EnvRef:punch_node](EnvRef-punch_node.html) - Punch node with the same effects that a player would cause
* [EnvRef:remove_node](EnvRef-remove_node.html) - Equivalent to set_node(pos, "air")
* [EnvRef:set_node](EnvRef-set_node.html) - Set node at position (node = {name="foo", param1=0, param2=0})
* [EnvRef:set_timeofday](EnvRef-set_timeofday.html) - val: 0...1; 0 = midnight, 0.5 = midday

NodeTimerRef
------------

Can be gotten via `minetest.env:get_node_timer(pos)`

* [NodeTimerRef:get_elapsed](NodeTimerRef-get_elapsed.html) - 
* [NodeTimerRef:get_timeout](NodeTimerRef-get_timeout.html) - 
* [NodeTimerRef:is_started](NodeTimerRef-is_started.html) - 
* [NodeTimerRef:set](NodeTimerRef-set.html) - 
* [NodeTimerRef:start](NodeTimerRef-start.html) - 
* [NodeTimerRef:stop](NodeTimerRef-stop.html) - 

ObjectRef
---------

Moving things in the game are generally these (basically reference to a C++ ServerActiveObject)

* [ObjectRef:getpos](ObjectRef-getpos.html) - returns {x=num, y=num, z=num}
* [ObjectRef:get_hp](ObjectRef-get_hp.html) - returns number of hitpoints (2 * number of hearts)
* [ObjectRef:get_inventory](ObjectRef-get_inventory.html) - returns the InvRef of the object
* [ObjectRef:get_wielded_item](ObjectRef-get_wielded_item.html) - returns the wielded item
* [ObjectRef:get_wield_index](ObjectRef-get_wield_index.html) - returns the index of the wielded item
* [ObjectRef:get_wield_list](ObjectRef-get_wield_list.html) - returns the name of the inventory list the wielded item is in
* [ObjectRef:moveto](ObjectRef-moveto.html) - interpolated move
* [ObjectRef:punch](ObjectRef-punch.html) - puncher = an another ObjectRef, time_from_last_punch = time since last punch action of the puncher direction: can be nil
* [ObjectRef:remove](ObjectRef-remove.html) - remove object (after returning from Lua)
* [ObjectRef:right_click](ObjectRef-right_click.html) - clicker = an another ObjectRef
* [ObjectRef:setpos](ObjectRef-setpos.html) - sets the position of the object
* [ObjectRef:set_armor_groups](ObjectRef-set_armor_groups.html) - armor_groups = {group1=rating, group2=rating, ...}
* [ObjectRef:set_hp](ObjectRef-set_hp.html) - set number of hitpoints (2 * number of hearts)
* [ObjectRef:set_properties](ObjectRef-set_properties.html) - set properties of an object
* [ObjectRef:set_wielded_item](ObjectRef-set_wielded_item.html) - replaces the wielded item, returns true if successful

LuaEntitySAO
------------

These are non-player moving things in the game. It inherits all the properties of `ObjectRef`

* [LuaEntitySAO:getacceleration](LuaEntitySAO-getacceleration.html) - 
* [LuaEntitySAO:getvelocity](LuaEntitySAO-getvelocity.html) - 
* [LuaEntitySAO:getyaw](LuaEntitySAO-getyaw.html) - 
* [LuaEntitySAO:get_entity_name](LuaEntitySAO-get_entity_name.html) - 
* [LuaEntitySAO:get_luaentity](LuaEntitySAO-get_luaentity.html) - 
* [LuaEntitySAO:setacceleration](LuaEntitySAO-setacceleration.html) - 
* [LuaEntitySAO:setsprite](LuaEntitySAO-setsprite.html) - Select sprite from spritesheet with optional animation and DM-style texture selection based on yaw relative to camera
* [LuaEntitySAO:settexturemod](LuaEntitySAO-settexturemod.html) - 
* [LuaEntitySAO:setvelocity](LuaEntitySAO-setvelocity.html) - 
* [LuaEntitySAO:setyaw](LuaEntitySAO-setyaw.html) - 

Player
------

These are players in the game. It inherits all the properties of `ObjectRef`

* [Player:get_inventory_formspec](Player-get_inventory_formspec.html) - returns formspec string
* [Player:get_look_dir](Player-get_look_dir.html) - get camera direction as a unit vector
* [Player:get_look_pitch](Player-get_look_pitch.html) - pitch in radians
* [Player:get_look_yaw](Player-get_look_yaw.html) - yaw in radians (wraps around pretty randomly as of now)
* [Player:get_player_name](Player-get_player_name.html) - returns "" if is not a player
* [Player:is_player](Player-is_player.html) - true for players, false for others
* [Player:set_inventory_formspec](Player-set_inventory_formspec.html) - Redefine player's inventory form. Should usually be called in on_joinplayer.

InvRef
------

Reference to an inventory

* [InvRef:add_item](InvRef-add_item.html) - add item somewhere in list, returns leftover ItemStack
* [InvRef:contains_item](InvRef-contains_item.html) - returns true if the stack of items
* [InvRef:get_list](InvRef-get_list.html) - return full list
* [InvRef:get_size](InvRef-get_size.html) - get size of a list
* [InvRef:get_stack](InvRef-get_stack.html) - get a copy of stack index i in list
* [InvRef:get_width](InvRef-get_width.html) - get width of a list
* [InvRef:is_empty](InvRef-is_empty.html) - return true if list is empty
* [InvRef:remove_item](InvRef-remove_item.html) - take as many items as specified from the list, returns the items that were actually removed (as an ItemStack)
* [InvRef:room_for_item](InvRef-room_for_item.html) - returns true if the stack of items can be fully added to the list
* [InvRef:set_list](InvRef-set_list.html) - set full list (size will not change)
* [InvRef:set_size](InvRef-set_size.html) - set size of a list
* [InvRef:set_stack](InvRef-set_stack.html) - copy stack to index i in list

ItemStack
---------

A stack of items. Can be created via `ItemStack(itemstack or itemstring or table or nil)`

* [ItemStack:add_item](ItemStack-add_item.html) - put some item or stack onto this stack, returns leftover ItemStack
* [ItemStack:add_wear](ItemStack-add_wear.html) - increases wear by amount if the item is a tool
* [ItemStack:clear](ItemStack-clear.html) - removes all items from the stack, making it empty
* [ItemStack:get_count](ItemStack-get_count.html) - returns number of items on the stack
* [ItemStack:get_definition](ItemStack-get_definition.html) - returns the item definition table
* [ItemStack:get_free_space](ItemStack-get_free_space.html) - returns get_stack_max() - get_count()
* [ItemStack:get_metadata](ItemStack-get_metadata.html) - returns metadata (a string attached to an item stack)
* [ItemStack:get_name](ItemStack-get_name.html) - returns item name (e.g. "default:stone")
* [ItemStack:get_stack_max](ItemStack-get_stack_max.html) - returns the maximum size of the stack (depends on the item)
* [ItemStack:get_tool_capabilities](ItemStack-get_tool_capabilities.html) - returns the digging properties of the item, or those of the hand if none are defined for this item type
* [ItemStack:get_wear](ItemStack-get_wear.html) - returns tool wear (0-65535), 0 for non-tools
* [ItemStack:is_empty](ItemStack-is_empty.html) - return true if stack is empty
* [ItemStack:is_known](ItemStack-is_known.html) - returns true if the item name refers to a defined item type
* [ItemStack:item_fits](ItemStack-item_fits.html) - returns true if item or stack can be fully added to this one
* [ItemStack:peek_item](ItemStack-peek_item.html) - copy (don't remove) up to n items from this stack, returns copied ItemStack, if quantity is omitted, quantity=1 is used
* [ItemStack:replace](ItemStack-replace.html) - replace the contents of this stack (item can also be an itemstring or table)
* [ItemStack:take_item](ItemStack-take_item.html) - take (and remove) up to n items from this stack, returns taken ItemStack, if quantity is omitted, quantity=1 is used
* [ItemStack:to_string](ItemStack-to_string.html) - returns the stack in itemstring form
* [ItemStack:to_table](ItemStack-to_table.html) - returns the stack in Lua table form

PseudoRandom
------------

A pseudorandom number generator. Can be created via `PseudoRandom(seed)`

* [PseudoRandom:next](PseudoRandom-next.html) - 

## PerlinNoise

A perlin noise generator. Can be created via `PerlinNoise(seed, octaves, persistence, scale)` or `minetest.env:get_perlin(seeddiff, octaves, persistence, scale)`

* [PerlinNoise:get2d](PerlinNoise-get2d.html) - 
* [PerlinNoise:get3d](PerlinNoise-get3d.html) - 

Afterword
---------

### Minetest Links

  * [Minetest](http://minetest.net/)
  * [Forum](http://minetest.net/forum/)
  * [Github](https://github.com/celeron55/minetest)
  * [Gamewiki](http://gamewiki.minetest.net/)

### Lua Links

  * [Lua Manual](http://www.lua.org/manual/5.1/)
  * [Learning Lua](http://lua-users.org/wiki/LearningLua)

### We're Social

  * [Facebook](http://www.facebook.com/pages/Minetest-c55/154629281259953)
  * [Twitter](https://twitter.com/Minetest_c55)
  * [Google +](https://plus.google.com/116830764303517937720)

### Chat with us

There are developers, modders, themers, server admins and players on IRC at [freenode](http://freenode.net/) on the channel #minetest ([chatlogs](http://irc.minetest.ru/minetest/))

[Webchat](http://webchat.freenode.net/?channels=minetest)