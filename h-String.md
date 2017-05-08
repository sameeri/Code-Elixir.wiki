### Inspecting various modules help

Given the knowledge that the `h` command gave us, we just want to go ahead and build a list of all the awesomeness Elixir has to offer.

### The **String** Module

```sh
iex> h String

* String

A String in Elixir is a UTF-8 encoded binary.

## Codepoints and graphemes

The functions in this module act according to the Unicode
Standard, version 6.3.0.

As per the standard, a codepoint is a single Unicode Character,
which may be represented by one or more bytes.

For example, the codepoint "├⌐" is two bytes:

    iex> byte_size("├⌐")
    2

However, this module returns the proper length:

    iex> String.length("├⌐")
    1

Furthermore, this module also presents the concept of
graphemes. A single grapheme can consist of multiple codepoints
that may be perceived as a single character by readers. For example,
the "├⌐" grapheme can be represented either as a single "e with acute"
codepoint (like above), or as the letter "e" followed by a
"combining acute accent" (two codepoints):

    iex> string = "\u0065\u0301"
    iex> byte_size(string)
    3
    iex> String.length(string)
    1
    iex> String.codepoints(string)
    ["e", "╠ü"]
    iex> String.graphemes(string)
    ["e╠ü"]

Although the example above is made of two characters, it is
perceived by users as one.

Graphemes can also be two characters that are interpreted
as one by some languages. For example, some languages may
consider "ch" as a grapheme. However, since this information
depends on the locale, it is not taken into account by this
module.

In general, the functions in this module rely on the Unicode
Standard, but do not contain any of the locale specific behaviour.

More information about graphemes can be found in the [Unicode
Standard Annex #29](http://www.unicode.org/reports/tr29/).
The current Elixir version implements Extended Grapheme Cluster
algorithm.

## String and binary operations

To act according to the Unicode Standard, many functions
in this module run in linear time, as they need to traverse
the whole string considering the proper Unicode codepoints.

For example, `String.length/1` will take longer as
the input grows. On the other hand, `Kernel.byte_size/1` always runs
in constant time (i.e. regardless of the input size).

This means often there are performance costs in using the
functions in this module, compared to the more low-level
operations that work directly with binaries:

  * `Kernel.binary_part/3` - retrieves part of the binary
  * `Kernel.bit_size/1` and `Kernel.byte_size/1` - size related functions
  * `Kernel.is_bitstring/1` and `Kernel.is_binary/1` - type checking function
  * Plus a number of functions for working with binaries (bytes)
    in the [`:binary` module](http://www.erlang.org/doc/man/binary.html)

There are many situations where using the `String` module can
be avoided in favor of binary functions or pattern matching.
For example, imagine you have a string `prefix` and you want to
remove this prefix from another string named `full`.

One may be tempted to write:

    iex> take_prefix = fn full, prefix ->
    ...>   base = String.length(prefix)
    ...>   String.slice(full, base, String.length(full) - base)
    ...> end
    iex> take_prefix.("Mr. John", "Mr. ")
    "John"

Although the function above works, it performs poorly. To
calculate the length of the string, we need to traverse it
fully, so we traverse both `prefix` and `full` strings, then
slice the `full` one, traversing it again.

A first attempt at improving it could be with ranges:

    iex> take_prefix = fn full, prefix ->
    ...>   base = String.length(prefix)
    ...>   String.slice(full, base..-1)
    ...> end
    iex> take_prefix.("Mr. John", "Mr. ")
    "John"

While this is much better (we don't traverse `full` twice),
it could still be improved. In this case, since we want to
extract a substring from a string, we can use `byte_size/1`
and `binary_part/3` as there is no chance we will slice in
the middle of a codepoint made of more than one byte:

    iex> take_prefix = fn full, prefix ->
    ...>   base = byte_size(prefix)
    ...>   binary_part(full, base, byte_size(full) - base)
    ...> end
    iex> take_prefix.("Mr. John", "Mr. ")
    "John"

Or simply use pattern matching:

    iex> take_prefix = fn full, prefix ->
    ...>   base = byte_size(prefix)
    ...>   <<_::binary-size(base), rest::binary>> = full
    ...>   rest
    ...> end
    iex> take_prefix.("Mr. John", "Mr. ")
    "John"

On the other hand, if you want to dynamically slice a string
based on an integer value, then using `String.slice/3` is the
best option as it guarantees we won't incorrectly split a valid
codepoint into multiple bytes.

## Integer codepoints

Although codepoints could be represented as integers, this
module represents all codepoints as strings. For example:

    iex> String.codepoints("ol├í")
    ["o", "l", "├í"]

There are a couple of ways to retrieve a character integer
codepoint. One may use the `?` construct:

    iex> ?o
    111

    iex> ?├í
    225

Or also via pattern matching:

    iex> <<aacute::utf8>> = "├í"
    iex> aacute
    225

As we have seen above, codepoints can be inserted into
a string by their hexadecimal code:

    "ol\u0061\u0301" #=>
    "ol├í"

## Self-synchronization

The UTF-8 encoding is self-synchronizing. This means that
if malformed data (i.e., data that is not possible according
to the definition of the encoding) is encountered, only one
codepoint needs to be rejected.

This module relies on this behaviour to ignore such invalid
characters. For example, `length/1` will return
a correct result even if an invalid codepoint is fed into it.

In other words, this module expects invalid data to be detected
when retrieving data from the external source. For example, a
driver that reads strings from a database will be
responsible to check the validity of the encoding.

## Patterns

Many functions in this module work with patterns. For example,
String.split/2 can split a string into multiple patterns given
a pattern. This pattern can be a string, a list of strings or
a compiled pattern:

    iex> String.split("foo bar", " ")
    ["foo", "bar"]

    iex> String.split("foo bar!", [" ", "!"])
    ["foo", "bar", ""]

    iex> pattern = :binary.compile_pattern([" ", "!"])
    iex> String.split("foo bar!", pattern)
    ["foo", "bar", ""]

The compiled pattern is useful when the same match will
be done over and over again. Note though the compiled
pattern cannot be stored in a module attribute as the pattern
is generated at runtime and does not survive compile term.
```