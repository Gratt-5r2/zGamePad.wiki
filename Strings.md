[← Control file format](https://github.com/Gratt-5r2/zGamePad/wiki/Control-file-format)

Strings are used in interactive hints. Those should be defined at the top of the file. To define a string, use the keyword `String`. Strings have the following format:
```
String [name]
  [langTag] [text]
  [langTag] [text]
  [langTag] [text]
```
For example:
```
String interact
    Rus "Взаимодействовать"
    Eng "Interact"
    Pol "Interakcja"
    Deu "Interagieren"

String remove_weapon
    Rus "Убрать оружие"
    Eng "Remove weapon"
    Pol "Chowanie broni"
    Deu "Waffe entfernen"
```

The language in the tag matches the language in SystemPack.ini.
If the file does not contain the user's language, English will be taken by default. If there is no English, then the first one.