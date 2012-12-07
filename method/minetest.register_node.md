minetest.register_node
======================

Description
-----------

Inserted into - minetest.registered_items[name]

Inserted into - minetest.registered_nodes[name]

Syntax
------

    register_node([string](../type/string.html) name, [Node](../type/Node.html) node_definition)

Examples
--------

    minetest.register_node("some_mod:test", {
    	description = "Test",
    	tiles = {"default_wood.png"},
    	groups = {snappy=2},
    })