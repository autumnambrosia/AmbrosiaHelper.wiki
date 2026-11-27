# Standalone Overworld Hooks

Right now this is the only thing that's here. It's called standalone overworld hooks because these are some overworld customization features that require hooks that I originally coded for various standalones of mine. And also right now there's only one of them because the other one is for a map that I haven't finished yet although like that's probably gonna take a while to release so there's a chance I end up porting it beforehand idk yet

## **Reverse Mountain Rotation** *[Port from [turnstile cataract](https://gamebanana.com/mods/742245)]*

Setting this to true in your map's .meta.yaml will reverse the direction that the mountain camera rotates when moving from point to point on the chapter select. *If you don't know what a .meta.yaml is or how to use it, [go here](https://github.com/EverestAPI/Resources/wiki/Map-Metadata)!*

This can be useful because by default, whenever the camera is pointing away from the mountain it'll rotate the wrong direction to get to the next point, and sometimes you don't want that. I haven't tested it but you should also be able to use this on normal mountain positions to.. give the player epilepsy? Maybe don't do that.

Here's an example .meta.yaml with the setting enabled for you to copy from:
```yaml
Mountain:
    Idle:
        Position: [ 0.116, 2.552, 3.165 ]
        Target: [ 1.882, 2.162, 4.019 ]
    Select:
        Position: [ 0.946, 2.333, 2.980 ]
        Target: [ 2.072, 2.117, 4.619 ]
    Zoom:
        Position: [ 1.964, 1.650, 4.096 ]
        Target: [ 3.964, 1.631, 4.108 ]
    Cursor: [ 2.216, 2.050, 4.036 ]
    State: 0
    ShowCore: false
    ShowSnow: false
    Rotate: false
AmbrosiaHelper:
    ReverseMountainRotation: true
```
You might want to change the mountain position on this though.. unless you want to use the same mountain position as turnstile cataract. If you do, I would be flattered...