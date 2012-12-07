minetest.register_authentication_handler
========================================

Description
-----------

See minetest.builtin_auth_handler in builtin.lua for reference

Syntax
------

    register_authentication_handler([function](../type/function.html) handler)

Examples
--------

    minetest.register_authentication_handler({
        get_auth = function(name) return {password="foo", priveleges={shout=true}} end,
        create_auth = function(name, password) end,
        set_password = function(name, password) return true end,
        set_privileges = function(name, privileges) end,
    })