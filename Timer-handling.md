## Shared traits among variations

- https://github.com/sudojunior/explosive-personality/issues/19
- All require a value in `storage` to be persistent across the save state

### Delta accumulation

```lua
script.on_init(function()
  storage.delta = 0
end)

script.on_event(defines.events.on_tick, function(event)
  storage.delta = storage.delta + 1
  if storage.delta < 216000 then return end -- 1 hour
  storage.delta = 0

  -- run event
end)
```

### Delta 'bleed'

```lua
function reset_timer()
  storage.timer = 216000
end

script.on_init(reset_timer)

script.on_event(defines.events.on_tick, function()
  storage.timer = storage.timer - 1
  if storage.timer > 0 then return end
  reset_timer()

  -- run event
end)
```