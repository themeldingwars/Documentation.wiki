```
1: restrict_movement
2: ??
4: (camera/aiming)
8: ?
16: restrict_weapon
32: ?
64: restrict_abilities
128: ?
256: ?
512: restrict_sprint
1024: restrict_melee (aux weapon)
2048: restrict_interaction
4096: knock_down (you are knocked down)
8192: ? (if set with knock_down, you stand up but the camera behaves as if you are knocked down. Maybe knockdown immunity.)
16384: (can walk through character bodies, maybe immune_physics )
32768: (movement input is inverted)

(nothing observed on higher bits yet)
```

Should exist:
```
immune_falldamage
immune_physics
immune_death
restrict_stumble

and 3 more
```