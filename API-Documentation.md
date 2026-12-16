# API Documentation

This page covers two public WeakAuras functions for addon authors using the 5.4.8 backport. For helpers available inside an aura, see [[Useful variables and functions within WeakAuras]].

## Commonalities

Check the return values documented for each function. Importing an aura involves a separate confirmation step in the options window.

## GenerateUniqueID

```lua
data.uid = WeakAuras.GenerateUniqueID()
```

### Parameters

None.

### Return Values

Returns a random 11-character string drawn from the 64-character WeakAuras alphabet. The generator does not check existing IDs for collisions.

## Import

Opens an import or update for review in WeakAuras. If you are in combat, WeakAuras defers opening the import window until combat ends.

```lua
WeakAuras.Import(exportString, nil, function(success, id)
  if success then
    print("Imported", id)
  end
end)
```

### Parameters

`WeakAuras.Import(inData, target, callbackFunc, linkedAuras)`

* `inData` accepts a WeakAuras export string or its decoded table. For a table, preserve the original numeric export format version (`v`), the primary aura (`d`) and any child auras (`c`). The export format version is separate from the aura’s `internalVersion`.
* `target` is optional. Pass an existing aura table or its UID to update it. When present, the incoming UID must match the target.
* `callbackFunc` is optional. WeakAuras calls it with `success` and `id` when the import window completes the operation.
* `linkedAuras` is optional. Leave it unset for a normal import.

### Return Values

Invalid import data can return `nil` and an error message. An invalid update target can return `false` and a message. The normal path can also return `nil` while the user is still reviewing the import. Use the callback to detect completion.
