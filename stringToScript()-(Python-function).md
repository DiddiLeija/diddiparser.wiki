# `stringToScript()` function

**\(Source: [`diddiparser.parser`](http://github.com/diddileija/diddiparser/blob/main/diddiparser/parser.py)\)**

This function, added at version 1.1.0, gives the availability to convert a large string to a clean sequence passed to the object 
**[`diddiparser.parser.DiddiScriptFile()`](https://github.com/DiddiLeija/diddiparser/wiki/DiddiScriptFile-(Python-object))** and their subclasses. It must be used as follows:

```python
# import diddiparser.parser.* to get the script handler
# and the new function "stringToScript"
from diddiparser.parser import *

# create a docstring
scr = """
!# any kind of valid DiddiScript sequence.
openfile('any/path/name/to/open.data');
pyrun('print("Done!")');
"""

# use "DiddiScriptFile", but replacing the "func"
# with "stringToScript":

file = DiddiScriptFile(scr,                # use the docstring, not as a filename
                       func=stringToScript # instead of io.open, use stringToScript
                       )
```

This works as the same under all of the `DiddiScriptFile` subclasses.