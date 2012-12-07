EnvRef:add_entity
=================

Description
-----------

Spawn Lua-defined entity at position

Returns ObjectRef, or nil if failed

Syntax
------

    [LuaEntitySAO](../type/LuaEntitySAO.html) add_entity([position](../type/position.html) pos, [Item](../type/Item.html) name)

Examples
--------

    minetest.add_entity({x=0, y=0, z=0}, "default:falling_node")