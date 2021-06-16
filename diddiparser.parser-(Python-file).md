# The [`diddiparser.parser`](http://github.com/diddileija/diddiparser/blob/main/diddiparser/parser.py) file

This is the complex interpreter for [DiddiScript](http://github.com/diddileija/diddiparser/wiki/DiddiScript-(Language)). It is the most important feature of DiddiParser. It includes the DiddiScript setup file handler.

## Contents

This will list the objects and useful variables on the file.

#### _class_ `diddiparser.parser.DiddiScriptFile()`

This object handles simple DiddiScript files. Refer to the [related wiki](http://github.com/diddileija/diddiparser/wiki/DiddiScriptFile-(Python-object)) for more information.

#### _class_ `diddiparser.parser.DiddiScriptSetup()`

Handler for DiddiScript [setup files](http://github.com/diddileija/diddiparser/wiki/Setup-File-(DiddiScript)). It is a subclass of `DiddiScriptSetupFile()`, and has the same attributes plus some specific methods and attributes. Refer to its [own page](http://github.com/diddileija/diddiparser/wiki/DiddiScriptSetup-(Python-object)) for more information.

#### _function_ `diddiparser.parser.demo()`

Demo function. It runs a simple demo and returns an output.

#### _function_ `diddiparser.parser.stringToScript()`

A function that can replace `io.open` for the parameter _func_ \(on [`DiddiScriptFile.__init__()`](http://github.com/diddileija/diddiparser/wiki/DiddiScriptFile-(Python-object))\) when you are using a local string instead of a file. The string must be placed on _pathname_.

View [its own page](https://github.com/DiddiLeija/diddiparser/wiki/stringToScript()-(Python-function)) to learn more.

_New since version 1.1.0._

#### _list_ `diddiparser.parser.KNOWN_FUNCS`

A list containing all the defined functions. It will be used by `DiddiScriptFile.runfile()`.

:warning: **WARNING:** Please don't modify this variable. Doing it can damage all the `DiddiScriptFile`/`DiddiScriptSetup` functions.

#### _exception_ `diddiparser.parser.DiddiScriptError`

The most common exception used by the objects on this file. It is a subclass of `SyntaxError`. 

You can use it on `try/except` blocks to be more specific on your exception handling.

#### _exception_ `diddiparser.parser.SuffixError`

Subclass of `DiddiScriptError`. It is raised when [`DiddiScriptFile()`](http://github.com/diddileija/diddiparser/wiki/DiddiScriptFile-(Python-object)) doesn't recognize the file extension.

**NOTE:** This exception name could change in the future.

#### _exception_ `diddiparser.parser.SuffixWarning`

Subclass of `UserWarning`. It is used by [`DiddiScriptFile()`](http://github.com/diddileija/diddiparser/wiki/DiddiScriptFile-(Python-object)) when `adapt` is set as True.

**NOTE:** This exception name could change in the future.
