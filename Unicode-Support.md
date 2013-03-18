GWEN TextObjects contain Unicode wide strings and narrow ASCII strings (i.e. the Unicode code points are lost on conversion). There doesn't seem much benefit in this. It may as well be full Unicode, since this information is only display in the GWEN UI.

### Refs
* See [GWEN issue on Unicode](https://github.com/garrynewman/GWEN/issues/3).

## Options

### wstring

* Make all GWEN strings wide strings. Remove TextObject.
* Convert the whole library to use wide strings.
* Allegro would have to convert to UTF8 on the fly (which it does now).

### TextObject contains UTF8

* TextObject contains wide string (UnicodeString).

