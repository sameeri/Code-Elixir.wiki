### Frustration

I have been a Windows user. Have been happy enough. Until now.

#### The tab completion

The elixir docs say:

`Put the module name followed by a . and then press tab. You will see a list of all functions`.

[find reference text]

This simply does not work in Windows. I used `cmd`, `MINGW32 bash`.

But.. but i want to know what functions are in a module.

I googled in haste and frustration.

`how to view all the functions in String module elixir`

### Reflection

http://stackoverflow.com/questions/28664119/in-elixir-is-there-any-way-to-get-a-module-to-list-its-functions

This question in Stackoverflow has good answers.

Out of this page, 

There are two pieces of essential information.

#### <Module>.module_info

The shell uses this function (apparently) to do autocomplete.

```sh
iex> Atom.module_info
[module: Atom,
 exports: [__info__: 1, to_char_list: 1, to_charlist: 1, to_string: 1,
  module_info: 0, module_info: 1],
 attributes: [vsn: [202245625676854633015400786633286184020]],
 compile: [options: [:debug_info], version: '6.0.1',
  time: {2016, 10, 9, 14, 29, 19},
  source: '/Users/jose/OSS/elixir/lib/elixir/lib/atom.ex'],
 md5: <<152, 39, 23, 53, 147, 46, 245, 43, 106, 12, 1, 192, 10, 59, 108, 84>>]
```

#### <Module>.__info__

The answer to my question is this function.

```sh
iex> String.__info__(:functions)
[at: 2, capitalize: 1, chunk: 2, codepoints: 1, contains?: 2, downcase: 1,
 duplicate: 2, ends_with?: 2, equivalent?: 2, first: 1, graphemes: 1,
 jaro_distance: 2, last: 1, length: 1, ljust: 2, ljust: 3, lstrip: 1, lstrip: 2,
 match?: 2, myers_difference: 2, next_codepoint: 1, next_grapheme: 1,
 next_grapheme_size: 1, normalize: 2, pad_leading: 2, pad_leading: 3,
 pad_trailing: 2, pad_trailing: 3, printable?: 1, replace: 3, replace: 4,
 replace_leading: 3, replace_prefix: 3, replace_suffix: 3, replace_trailing: 3,
 reverse: 1, rjust: 2, rjust: 3, rstrip: 1, rstrip: 2, slice: 2, slice: 3,
 split: 1, split: 2, split: 3, split_at: 2, splitter: 2, splitter: 3,
 starts_with?: 2, strip: 1, ...]
```

Pretty cool. I am glad the tab inside windows did not work.

Any day, i will depend on a language's own constructs than a tool like the `cmd`.


### Where is my break menu?

I have used to fire `iex` up using various ways.

Also tried using the `--werl` switch.

But `Ctrl+c` just quits.

Never shows me the break menu.

I don't know why.

But that is rather irritating.

Because, the break menu promises a lot of interesting information and i cant see it.

That makes me unhappy.
