minetest.register_entity
========================

Description
-----------

Inserted into - minetest.registered_entities[name]

Syntax
------

    register_entity([string](../type/string.html) name, [Entity](../type/Entity.html) entity_definition)

Examples
--------

    minetest.register_entity("default:some_entity", {
    	physical = true,
    	collisionbox = {0,0,0,0,0,0},
    	visual = "sprite",
    	textures = {"default_tree.png"},
    })