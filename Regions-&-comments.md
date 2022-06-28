[← Control file format](https://github.com/Gratt-5r2/zGamePad/wiki/Control-file-format)

### Regions 
If you use Notepad++, you can split file into blocks that can be collapsed. To create a region, use directive `#region name` `#endregion`. For example:
```
#region strings
 // TODO
#endregion

#region fight scheme
 // TODO
#endregion
```


### Comments
If you want to deactivate a line, use `//` at the start of the line.
```
// this is a comment
KeyRecord // this is NOT a comment
```

