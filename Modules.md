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

### Elixir code constructs

The constructs that elixir provides us are `Modules` and `functions`.

Awesome. Lets go and write code then.

### Can we define functions randomly?

What does that question even mean? 

Well, can i just go and define a function and invoke it?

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

```sh
iex(1)> defmodule MathFun do
...(1)> def sum(a,b) do     
...(1)> a + b               
...(1)> end                 
...(1)> end
{:module, MathFun,
 <<70, 79, 82, 49, 0, 0, 4, 180, 66, 69, 65, 77, 69, 120, 68, 99, 0, 0, 0, 157,
   131, 104, 2, 100, 0, 14, 101, 108, 105, 120, 105, 114, 95, 100, 111, 99, 115,
   95, 118, 49, 108, 0, 0, 0, 4, 104, 2, ...>>, {:sum, 2}}

```

Cool. It didn't crash. 

I half expected that i typed in bad code.

### Invoking functions

But, i think we should make mistakes. No worries.

For example, i wanted to invoke my function `sum` inside the `MathFun` module.

Elixir follows the `.` notations. So anyone who has experience with other programming languages should immediately co-relate to this. And easily remember.

```sh
iex(2)> MathFun.sum 
** (UndefinedFunctionError) function MathFun.sum/0 is undefined or private. Did you mean one of:

      * sum/2

    MathFun.sum()

```
In a bit of excitement, i had forgotten my values.

To work in every new environment, it takes time for me.

Muh eyes, hands, brain everything has to align.

I know this. This is a personality trait.

But i think by making mistakes, i learn.

And i am okay with that.

```sh
iex(3)> MathFun.sum 2, 3
5
iex(4)> MathFun.sum(11, -9)
2
```

Awesome.

My module and the function inside it are all working.

I can invoke the functions in two ways.

With parentheses `()` and without. 

And that reminds me of Ruby. 

And it should, anyway.

### Elixir - Influenced by Ruby's productivity

Developer `Productivity` is key for Jose Valim and being a core contributor of Rails, he has carefully thought of how code in Elixir should look like and feel like.

And the `def .. end`, `defmodule .. end` should look very familiar for rubyists.

And of course, before elixirconf was a thing, elixir was introduced to the ruby community.

Usually i write a test for that, but this is the shell. 

And i don't write tests for code i type in shells.

