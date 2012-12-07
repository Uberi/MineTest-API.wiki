EnvRef:add_item
===============

Description
-----------

Spawn item

Returns ObjectRef, or nil if failed

Syntax
------

    [LuaEntitySAO](../type/LuaEntitySAO.html) add_item([position](../type/position.html) pos, [Item](../type/Item.html) name)

Examples
--------

    minetest.add_item(player:getpos(), "default:pick_mese")