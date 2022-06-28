[← Control file format](https://github.com/Gratt-5r2/zGamePad/wiki/Control-file-format)

A bind is a prescription of an event that includes emulation object and conditions. Hints are part of the bind.\
The general structure of the bind starts with the word `KeyRecord` and has the following format:
```
KeyRecord [modifier]
  Id          [key name]
  Combination [gamepad keys]
  Emulation   [engine logical and absolute keys]
  Condition   [engine logical, absolute keys or logical functions]
  Help        [name of the hint]
```
Example:
```
KeyRecord
  Id          StopUsingPicklock
  Combination JOY_B
  Emulation   KEY_DOWN
  Condition   Cond_InterfaceIsOpen, Cond_UsesPicklock, !JOY_B

KeyRecord Toggled
  Id          ReturnToHumanForm
  Combination JOY_A
  Emulation   KEY_RETURN
  Condition   Cond_InTransformation
  Help        end_transform

KeyRecord
  Id          QuickRingSelectSlot
  Combination JOY_RSTICK_FULL
  Condition   !Cond_InventoryIsOpen, Cond_IsOverlayTop
  Help        focus_item
```
- Id - register your key so that other users can override it.
- [modifier] - is a special key which can be empty, or take the value `toggled`.\
If the value is empty, then bind will work as long as the player holds down the specified buttons.\
If the value is `empty`, then bind will work only the once time as the player holds down the specified buttons.
- Combination - these are the gamepad buttons that the player must hold to activate the bind.
- Emulation - which buttons will be emulated. You can specify absolute buttons, or that are defined in the game settings (logical).
- Condition - under what conditions the bind can be activated. To invert condition, use the operator `!` before the operand (`!Cond_IsOverlayTop`, `!JOY_B`)
- Help - name of the text string with a hint which will be displayed when the `Conditions` are met.


- [gamepad keys]         - [list of the keys](https://github.com/Gratt-5r2/zGamePad/wiki/Gamepad-keys)
- [engine logical keys]  - [list of the keys](https://github.com/Gratt-5r2/zGamePad/wiki/Engine-logical-keys)
- [engine absolute keys] - [list of the keys](https://github.com/Gratt-5r2/zGamePad/wiki/Engine-absolute-keys)
- [logical functions]    - [list of the functions](https://github.com/Gratt-5r2/zGamePad/wiki/Logical-functions)

All operators are optional! This means if bind should only show a hint, it doesn 't have to contain `Combination`.