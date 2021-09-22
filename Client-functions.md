## noclip package need to be Loaded BEFORE your package and imported in your script with
```
local noclip = ImportPackage("noclip")
```

## Functions

### EnableNoclip(enabled)
#### Returns true on success, false on error

### IsNoclipEnabled()
#### Returns true if enabled, false if not

### GetNoclipToggleKey()
#### Returns the noclip toggle key

### SetCanChangeSpeedWithMouse(enabled)
* enabled : can the player change the noclip speed while in noclip mode ?
#### Returns nil

### CanToggleNoclipWithKey(enabled)
* enabled : can the player enable the noclip with the toggle key
#### Returns nil

### SetNoclipSpeed(n_speed)
* n_speed : noclip speed
#### Returns true on success, false on error

### SetNoclipPlayerLocation(x, y, z)
* x, y, z : location to teleport the player to
#### Returns true on success, false on error

