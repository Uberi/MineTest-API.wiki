InvRef:set_list
===============

Description
-----------

set full list (size will not change)

Syntax
------

    set_list([string](../type/string.html) listname, [table](../type/table.html) list)

Examples
--------

    inventory:set_list("main", {ItemStack("default:mese 99"), ItemStack("default:pick_mese")})