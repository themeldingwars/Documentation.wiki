```
2^0: restrict_movement
2^1: ??
2^2: restrict_camera/aim
2^3: ?
2^4: restrict_weapon
2^5: ? (seems to remove the character hitbox)
2^6: restrict_abilities
2^7: ?
2^8: ? (maybe immune_falldamage)
2^9: restrict_sprint
2^10: restrict_melee (aux weapon)
2^11: restrict_interaction
2^12: knock_down (you are knocked down)
2^13: ? (if set with knock_down, you stand up but the camera behaves as if you are knocked down. Maybe knockdown immunity.)
2^14: (can walk through character bodies, maybe immune_physics )
2^15: (movement input is inverted)

(nothing observed on higher bits yet)
```

Should exist:
```
immune_falldamage
immune_physics
immune_death
restrict_stumble
```