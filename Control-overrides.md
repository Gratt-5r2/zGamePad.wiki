[← Control file format](https://github.com/Gratt-5r2/zGamePad/wiki/Control-file-format)

If you want to change or remove binds from another controls file, use `KeyDisable` word.

Format:
```
KeyDisable [fileName].[Id]
```
- `fileName` is a name of the short target file name without extension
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