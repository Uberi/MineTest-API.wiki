minetest.register_globalstep
============================

Description
-----------

Called every server step, usually interval of 0.05s

Syntax
------

    register_globalstep([function](../type/function.html) function([float](../type/float.html) dtime))

Examples
--------

    minetest.register_globalstep(function(dtime)
    	if dtime > 0.5 then
    		print("lag spike!")
    	end
    end)