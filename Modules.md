The interactive shell (iex) is great.

* We can type in stuff. And the shell immediately provides feedback.

* I can play around with types.

* I can inspect information for values.

* I can see what functions a standard library module has.

* I can get help on a standard library module.

* And I can get help for a function that is part of a standard module.


That is Awesome! 

Now i want to write my own code.

Where do i begin?

Should i start typing out code in the shell?

How do i create code inside files?

How do i compile them?

How do I structure my projects?

Oh! When will I learn elixir?

### Constructs

Every language has constructs.

We need to learn the constructs first.

For example lets take C#. It is a multi-paradigm language. But the fundamental elements of the language are built on top of object-oriented principles. The `class` is the most important construct. You can define how the class will behave, what data(state) it is going to have, what data is visible and what methods are exposed. And so on.

There is a set of things that can be done.

Code execution happens in the context of an object.

Let us take JavaScript. The primary construct is the `function`. You can create functions, invoke them, create types out of them using them as constructor functions, and so on. As the world poured in thoughts, the language is evolving.

The constructs that elixir provides us are `Modules` and `functions`.

### Can we define functions randomly?

What does that question even mean? 

Well, can i just go and type a function and invoke it?

Like, elixir is supposed to be functional. Right?

In JavaScript, i can just go ahead to my browser console and type a function and play around with my thoughts.

Let us try it out.

To define a function, i have to use the `def <function_name> body end`

```elixir
Erlang/OTP 19 [erts-8.1] [64-bit] [smp:4:4] [async-threads:10]

Interactive Elixir (1.3.4) - press Ctrl+C to exit (type h() ENTER for help)
iex(1)> def sum(a,b) do
...(1)> a + b
...(1)> end
** (ArgumentError) cannot invoke def/2 outside module
    (elixir) lib/kernel.ex:4275: Kernel.assert_module_scope/3
    (elixir) lib/kernel.ex:3277: Kernel.define/4
    (elixir) expanding macro: Kernel.def/2
             iex:1: (file)
```

Boom! Roasted. Can't do that, buddy!

Let us try to read the `Error` and the `stacktrace`.

It looks like, functions cannot live by themselves.

They need to be a part of `modules`.

That is interesting.

### Modules

Well, what are modules then?

Modules are containers for a group of functions.

functions are scoped inside modules.

Okay, well how then do we create a module?

I have to use the `defmodule <module_name> body end`

Great!

Let us go ahead and create a module.


