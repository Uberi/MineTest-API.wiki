NodeMetaRef
===========

Description
-----------

Reference to the extra data and functionality stored in a node.

Can be obtained using `minetest.env:get_nodemeta(pos)`.

Syntax
------

    NodeMetaRef:set_string(name, value)
    NodeMetaRef:get_string(name)
    NodeMetaRef:set_int(name, value)
    NodeMetaRef:get_int(name)
    NodeMetaRef:set_float(name, value)
    NodeMetaRef:get_float(name)
    NodeMetaRef:get_inventory() -> InvRef
    NodeMetaRef:to_table() -> nil or {fields = {...}, inventory = {list1 = {}, ...}}
    NodeMetaRef:from_table(nil or {})