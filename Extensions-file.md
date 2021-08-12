# DiddiParser extensions file (`diddi_extensions.py`)

These files (formerly named `diddi_extensions.py`) lets us to define new functions to use on the standard DiddiScript code.

## Scheme

The module `diddiparser.parser` has included a `define_func()` function to include features to use on DiddiScript.

```python
# diddi_extensions.py - DiddiParser extensions

from diddiparser.parser import define_func

def my_function(text):
    print(text)

define_func("echo", my_function)
```

## Usage

On the above example, we are defining an `echo` function that runs the Python `print()`. After that, we can have a simple DiddiScript file:

```
!# Sample code of DiddiScript

echo("hello world!");
```

Then, we run on the console:

```
diddiparser example.diddi --use-extensions
```

And we finally get:

```
hello world!
```