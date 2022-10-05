[← Control file format](https://github.com/Gratt-5r2/zGamePad/wiki/Control-file-format)

If you want to change or remove binds from another controls file, use `KeyDisable` word.  
You can find default controls [here](https://github.com/Gratt-5r2/zGamePad/blob/master/Utils/controls.gamepad).

Format:
```
KeyDisable [fileName].[Id]
```
- `fileName` is a short name without extension of the target file
- `id` is a key of the bind.


Example:
```cpp
// remove key from the main controls file
KeyDisable Controls.ArrowDown

// create new key based on the same buttons
KeyRecord Toggled
  Id          ArrowDownNew
  Combination JOY_DOWN
  Emulation   GAME_DOWN
```