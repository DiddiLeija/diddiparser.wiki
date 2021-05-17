# The [`diddiparser.parser`](http://github.com/diddileija/diddiparser/blob/main/diddiparser/parser.py) file

This is the complex interpreter for [DiddiScript](http://github.com/diddileija/diddiparser/wiki/DiddiScript-(Language)). It is the most important feature of DiddiParser. It includes the DiddiScript setup file handler.

## Contents

This will list the objects and useful variables on the file.

#### _class_ `diddiparser.parser.DiddiScriptFile()`

This object handles simple DiddiScript files. Refer to the [related wiki](http://github.com/diddileija/diddiparser/wiki/DiddiScriptFile-(Python-object)) for more information.

#### _class_ `diddiparser.parser.DiddiScriptSetup()`

Handler for DiddiScript [setup files](http://github.com/diddileija/diddiparser/wiki/Setup-File-(DiddiScript)). It is a subclass of `DiddiScriptSetupFile()`, and has the same attributes plus some specific methods and attributes. Refer to its [own page](http://github.com/diddileija/diddiparser/wiki/DiddiScriptSetup-(Python-object)) for more information.

#### _list_ `KNOWN_FUNCS`

A list containing all the defined functions. It will be used by `DiddiScriptFile.runfile()`.

:warning: **WARNING:** Please don't modify this variable. Doing it can damage all the `DiddiScriptFile`/`DiddiScriptSetup` functions.