EnvRef:get_perlin
=================

Description
-----------

Return world-specific perlin noise (int(worldseed)+seeddiff)

Syntax
------

    [PerlinNoise](../type/PerlinNoise.html) get_perlin([integer](../type/integer.html) seeddiff, [integer](../type/integer.html) octaves, [float](../type/float.html) persistence, [integer](../type/integer.html) scale)

Examples
--------

    minetest.env:get_perlin(1234, 3, 0.7, 150)