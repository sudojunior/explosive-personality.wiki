_Initially a fault fixed with [the first patch](https://github.com/sudojunior/explosive-personality/releases/tag/v0.0.2) of the mod control code. Both [Spontaneous Combustion](https://mods.factorio.com/mod/spontaneous-combustion) and [Heart Attack](https://mods.factorio.com/mod/heart-attack) still have this problem, which went unnoticed until this mod was made._

## Target parameters (position & surface)

> ```lua
> -- player - select from connected players
>
> -- Target camera viewport (Player/Map)
> player.position
> player.surface
>
> -- Target through player
> player.physical_position
> player.physical_surface
>
> -- Target through entity
> player.character.position
> player.character.surface
> ```
> [PR #31 (comment)](https://github.com/sudojunior/explosive-personality/pull/31#issuecomment-3568573978)

While initially a problem, it could also return as a feature (opt-in of course). This does open the door to exploiting the targeting mechanic against the enemy biters or rival teams, but I believe it would be far beyond my control then.

```
  Field: explosive-personality-interval-target
Options:
  - character
  - camera
  - both
  - random
```

---

Forcibly calling `<player>.character.die()` may not be necessary for projectile explosives that sufficiently eliminate the player without intervention, but that may also change with the advancement of power armour shields.