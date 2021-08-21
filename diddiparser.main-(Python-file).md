# The [`diddiparser.main`](http://github.com/diddileija/diddiparser/blob/main/diddiparser/main.py) file

This is the file for the command-line interface, \(this includes the console script `diddiparser` described on [`setup.py`](http://github.com/diddileija/diddiparser/blob/main/setup.py)\).

The CLI has the following options:

- `[FILE]`: The file to be parsed.
- `-d | --demo`: Option to play the demo file.
- `-v | version`: Print the package version.
- `-s | --is-setup`: Label if you are opening a [DiddiScript setup file](http://github.com/diddileija/diddiparser/wiki/Setup-file-(DiddiScript)), to be parsed with the specified handler.
- `--use-extensions`: Look for a DiddiScript [extensions file](https://github.com/DiddiLeija/diddiparser/wiki/Extensions-file) to run the file.

## Contents

#### _function_ `diddiparser.main.get_parser()`

Get the command-line parser used by `diddiparser.main.main()`. It uses the Python module **[`argparse`](http://docs.python.org/3.8/library/argparse.html)** to extract the options.

#### _function_ `diddiparser.main.verify_args(parser, opts)`

Check if the args are compatible. Because of the special attributes of each option, some of them cannot be defined together:

- `[FILE]` and `--demo`: You can only run **one or another.**
- `--is-setup` and `--demo`: **`--is-setup` requires a `[FILE]`**, which is **uncompatible with `--demo`**.

#### _function_ `diddiparser.main.parse_args(parser)`

Main function for the command-line interface. It gets the parser from `diddiparser.main.get_parser()`.

#### _function_ `diddiparser.main.main()`

Run the previous functions for the `__main__` level CLI.

## Usage

- To run a simple DiddiScript file:

```
diddiparser ramz.diddi # ramz.diddi is just an example
```

- To run a DiddiScript file with the setup mode:

```
diddiparser -s ramz.diddi
```

- To run the demo:

```
diddiparser --demo | diddiparser -d
```

- To view the version of DiddiParser:

```
diddiparser --version | diddiparser -v
```

- To use an extensions file:

```
diddiparser --use-extensions sample.diddi
```