# Commentaries on DiddiScript

Like in most of the languages, DiddiScript allows us to generate commentaries that will be ignored by the interpreter. They are mentioned on [GRAMMAR.md](http://github.com/diddileija/diddiparser/blob/main/GRAMMAR.md). There are, at least, 2 types of commentaries:

- Single line comments
- Block comments

## Single line comments

These comments only cover a piece of a line in the code, like the Python `#` or the JavaScript `//`. DiddiScript created a special comment sign: **`!#`**. It works like this:

```
!# This comment covers a whole line

anyFunction(...); !# This one only covers a part of the line
```

## Block comments

They are inspired on the C/C++ block comments:

```cpp
/*
  This is a C++ block comment
  It works fine... DiddiScript wanted 
  to implement it, too.
*/

#include <stdio.h>
anyCode();
```

DiddiScript uses a similar sketch for block commentaries:

```
/*
  DiddiScript block commentary example

  Tells the people that we are making a Python
  execution from DiddiScript.
*/

pyrun(...);
```

## Commentary usage

They are for general use. In most of the cases, it is useful for describing what is the code doing there. Also, you can comment a block of code that is not working, or add a license advisory. Use the commentaries to improve your programming!