minetest.rollback_revert_actions_by
===================================

Description
-----------


Revert latest actions of someone

actor: "player:", also "liquid".

Syntax
------

    [boolean](../type/boolean.html), [table](../type/table.html) rollback_revert_actions_by([string](../type/string.html) actor, [integer](../type/integer.html) seconds)

Examples
--------

    local success, log = minetest.rollback_revert_actions_by("player:foobar", 120)