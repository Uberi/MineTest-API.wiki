minetest.item_drop
==================

Description
-----------

Drop the item

Syntax
------

    item_drop([ItemStack](../type/ItemStack.html) itemstack, [ObjectRef](../type/ObjectRef.html) dropper, [position](../type/position.html) pos)

Examples
--------

    minetest.item_drop(item, digger, digger:getpos())