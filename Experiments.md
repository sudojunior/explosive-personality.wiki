## [Space Exploration](https://mods.factorio.com/mod/space-exploration?from=search) with pre-0.0.2 behaviour

_Also being explored in [Entity target](Entity-target) to return as a feature (patched with [PR #31](https://github.com/sudojunior/explosive-personality/pull/31), re-requested with [Issue #33](https://github.com/sudojunior/explosive-personality/issues/33))._

It has been theorised, with [@ThatTallSteve](https://github.com/thattallsteve), that the death interval occurring in the SE star map **and** destroying one or more entities part of the solar system or universe... could crash the game. Have yet to confirm this, but it would be worth exploring. _Each entity has 100 health, regardless of type or size - if they are not marked as invulnerable to damage... 😬_

The optional alternative would be to trigger a forced [`server_save`](https://lua-api.factorio.com/latest/classes/LuaGameScript.html#server_save) or [`auto_save`](https://lua-api.factorio.com/latest/classes/LuaGameScript.html#auto_save), which would ultimately override most built-in auto save functions. Not a desired outcome, personally.

## [Far Reach](https://mods.factorio.com/mod/far-reach)

TBC