# The `diddiparser.parser.DiddiScriptSetup()` object

It is a subclass of **[`DiddiScriptFile()`](https://github.com/diddileija/diddiparser/wiki/DiddiScriptFile-(Python-object))**, and inherited most of the attributes. But also includes these unique attributes:

## `DiddiScriptSetup.__init__(self, pathname, func=io.open, ...)` (modified)

Constructor. It uses `DiddiScriptFile.__init__` and also tries to extract the setup arguments. It can raise `DiddiScriptError` if something does not match.

## `DiddiScriptSetup.isRamzEdProduct()`

Called on the constructor. It verifies the `ramz.diddi` definitions. If it doesn't match, returns False. If they match, return True.