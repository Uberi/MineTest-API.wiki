minetest.sound_play
===================

Description
-----------

spec = SimpleSoundSpec

parameters = sound parameter table

Syntax
------

    [soundhandle](../type/soundhandle.html) sound_play([simplesoundspec](../type/simplesoundspec.html) spec, [sound](../type/sound.html) parameters)

Examples
--------

    minetest.sound_play("default_place_node", {gain=1.0, to_player="foobar"})