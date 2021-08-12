# The DiddiScript language

```
!# "Hello from DiddiScript"
!# (Say that with Python code)

pyrun('print("Hello from DiddiScript")');
```

## Simple info

- Creator: Diego Ramirez \(@DiddiLeija on [GitHub](http://github.com/diddileija)\)
- Interpreter: [**"DiddiParser"**](http://github.com/diddileija/diddiparser), written on pure Python
- Interpreter first release: [1.0.0](http://pypi.org/project/diddiparser/1.0.0)
- Interpreter stable release: [1.1.1](http://pypi.org/project/diddiparser) \(doesn't include "on development" versions, which might be newer\)
- Common uses:
  - _Ramz Editions_ product usage (comming soon!)
  - Run code or shell calls on a single place

## Language History

**"DiddiScript"** is the name of a workflow controller for **`Ramz Editions` Products** \(those created by Diego Ramirez and friends\). They will be released on the future, you will see. But the language was created before to ensure a good environment for running them. 

[**"DiddiParser"**](http://github.com/diddileija/diddiparser) is the interpreter for DiddiScript. On May 14, 2021, the first public release [**1.0.0**](http://pypi.org/project/diddiparser/1.0.0) was launched. It also implemented functions to run Python code and native shell calls \(with the Python function `subprocess.run()`\). It used a pure Python package for interpreting. Then, it started to read DiddiScript [setup files](http://github.com/DiddiLeija/diddiparser/wiki/Setup-file-(DiddiScript)) (a special type of DiddiScript to label Ramz Editions Products). For the **1.1.1 release**, they wanted to enhance the DiddiScript parsing, like the commentary parsing,
the console script handling, etc.

At _August 11, 2021_, [Diego Ramirez](https://github.com/DiddiLeija) introduced function definitions via an [extensions file](http://github.com/DiddiLeija/diddiparser/wiki/Extensions-file), giving the option for the users to extend the DiddiScript parser using Python.

## Grammar

The complete grammar guide is [here](https://github.com/DiddiLeija/diddiparser/blob/main/GRAMMAR.md).