# Custom Anchor Function

The custom anchor function is updated on trigger update and should return a frame.

With a Cast trigger set to **Player**, this function anchors the aura to the cast target’s unit frame when available.
```lua
function()
    if aura_env.state and aura_env.state.destUnit then
        return WeakAuras.GetUnitFrame(aura_env.state.destUnit)
    end
end
```

For dynamically anchoring multiple auras to multiple frames, refer to dynamic group [Custom Grow Functions](https://github.com/NoM0Re/WeakAuras-MoP/wiki/Custom-Dynamic-Group#custom-grow) and [Group by Frame](https://github.com/NoM0Re/WeakAuras-MoP/wiki/Custom-Dynamic-Group#group-by-frame)
