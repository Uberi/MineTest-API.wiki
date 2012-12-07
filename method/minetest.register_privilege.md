minetest.register_privilege
===========================

Description
-----------

definition: "description text"

definition: {
description = "description text",
give_to_singleplayer = boolean, -- default: true
}

Syntax
------

    register_privilege([string](../type/string.html) name, [privilege](../type/privilege.html) privilege_definition)

Examples
--------

    minetest.register_privilege("polky", {
    	decription = "Can do the holky-polky",
    })