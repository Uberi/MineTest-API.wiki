ItemStack:peek_item
===================

Description
-----------

copy (don't remove) up to n items from this stack, returns copied ItemStack, if quantity is omitted, quantity=1 is used

Syntax
------

    [ItemStack](../type/ItemStack.html) peek_item([integer](../type/integer.html) quantity)

Examples
--------

    local item = stack:peek_item(3)