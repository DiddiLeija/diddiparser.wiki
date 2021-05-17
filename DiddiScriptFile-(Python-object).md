# `diddiparser.parser.DiddiScriptFile()` object

_\(Do not confuse with [`DiddiScriptSetup()`](http://github.com/diddileija/diddiparser/wiki/DiddiScriptSetup-(Python-object))\)_

This object is the basic handler for DiddiScript files. It extracts the comments and run the commands from file.

## Attributes

#### _classmethod_ `DiddiScriptFile.__init__(self, pathname, func=io.open(), adapt=False, py_locals=None)`

Constructor. It will use _func_ to open a stream with _pathname_. By default, _func_ is the standard `io.open(pathname, "r")`. The constructor will refuse _pathname_ if it doesn't ends with [`.diddi`](http://github.com/diddileija/diddiparser/wiki/DiddiScript-(Language)), except when _adapt_ is True, in that case it will ignore the file extension. _py\_locals_ is used on the DiddiScript `pyrun()` function, and it is commonly not needed.

This constructor calls inmediately `DiddiScriptFile.extractcode()`.

#### _classmethod_ `DiddiScriptFile.extractcode(self)`

This method removes the block comments \(begins with "`/*`" and ends with "`*/`"\) and single line comments \(begin with "`!#`"\). Commonly, there is no reason to call this method manually.

#### _classmethod_ `DiddiScriptFile.runfile(self)`

Execute the extracted code. When an exception ocurred, it will use the Python `traceback.print_exc()` and the output is printed on `sys.stdout`/`sys.stderr`.