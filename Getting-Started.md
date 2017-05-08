### Prerequisites

**Erlang >  18.0**

### Install

Install the dependency `Erlang` first, then `Elixir`.

I run windows. 

Windows installer installs Erlang for us. http://elixir-lang.org/install.html#windows

### Install locations

```sh
$ which elixir
/c/Program Files (x86)/Elixir/bin/elixir
```

### Inspect the `bin` directory

```sh
$ cd /c/Program Files (x86)/Elixir/bin/elixir
$ ls
elixir*  elixir.bat  elixirc*  elixirc.bat  iex*  iex.bat  mix*  mix.bat  mix.ps1
```

### Type some code

We can use the interactive elixir tool `iex` to quickly get started and learn the language.

```sh
$ iex
Eshell V8.1  (abort with ^G)
Interactive Elixir (1.3.4) - press Ctrl+C to exit (type h() ENTER for help)
```

Okay! Interactive Elixir has started. Awesome.

Let's get some help here.

```sh
iex(1)> help
** (CompileError) iex:1: undefined function help/0
```

What?

I just took a big guess here. 

Looking closely, `iex` says type `h()`. duh!

```
iex(1)> h
* IEx.Helpers

Welcome to Interactive Elixir. You are currently
seeing the documentation for the module `IEx.Helpers`
which provides many helpers to make Elixir's shell
more joyful to work with.

This message was triggered by invoking the helper `h()`,
usually referred to as `h/0` (since it expects 0 arguments).

You can use the `h` function to invoke the documentation
for any Elixir module or function:

    h Enum
    h Enum.map
    h Enum.reverse/1

You can also use the `i` function to introspect any value
you have in the shell:

    i "hello"

There are many other helpers available:

  * `b/1`           - prints callbacks info and docs for a given module
  * `c/1`           - compiles a file into the current directory
  * `c/2`           - compiles a file to the given path
  * `cd/1`          - changes the current directory
  * `clear/0`       - clears the screen
  * `flush/0`       - flushes all messages sent to the shell
  * `h/0`           - prints this help message
  * `h/1`           - prints help for the given module, function or macro
  * `i/1`           - prints information about the given data type
  * `import_file/1` - evaluates the given file in the shell's context
  * `l/1`           - loads the given module's beam code
  * `ls/0`          - lists the contents of the current directory
  * `ls/1`          - lists the contents of the specified directory
  * `nl/2`          - deploys local beam code to a list of nodes
  * `pid/1`         - creates a PID from a string
  * `pid/3`         - creates a PID with the 3 integer arguments passed
  * `pwd/0`         - prints the current working directory
  * `r/1`           - recompiles the given module's source file
  * `recompile/0`   - recompiles the current project
  * `respawn/0`     - respawns the current shell
  * `s/1`           - prints spec information
  * `t/1`           - prints type information
  * `v/0`           - retrieves the last value from the history
  * `v/1`           - retrieves the nth value from the history

Help for all of those functions can be consulted directly from
the command line using the `h` helper itself. Try:

    h(v/0)

To learn more about IEx as a whole, just type `h(IEx)`.
```

Beautiful.

### <3 interactive interaction

Whenever, a programming language development environment provides a tool to quickly interact and type stuff out, it makes
me happy. 

This is like ruby's irb.
Or Node's REPL.

I do not have to real code. I am just playing around here.


### Observations

I spend a little time reading out all that text the h() command blurted out.

* The documentation seems to be in `markdown` format. Very interesting.
* The h() command i ran, prints documentation for the `IEx.Helpers` module.
* It looks like the IEx.helpers module hosts a set of useful utility commands.
* For instance to know more about the type of a particular value, i could use `i` as `i 42`.
* I could have also used `h` simply instead of `h()`.
* There are two versions of h. A plain h, that is denoted as `h/0` and one that takes in a parameter denoted as `h/1`.
* So simply typing h gives me this page of information.
* More specifically i could do `h(i)` or `h i`.
