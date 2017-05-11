Saibaba Vinayakaya Namaha! Saraswati Devi

[Every page](https://hexdocs.pm/iex/1.0.5/IEx.html), [every post](http://blog.plataformatec.com.br/2016/03/how-to-quit-the-elixir-shell-iex/) shows me a display of the break menu inside the interactive shell(iex).

But i don't seem to see it in my shell.

#### ConEmu
```sh                                                                    
sameeri@smarryboyina MINGW32 ~                                               
$ iex                                                                        
Eshell V8.1  (abort with ^G)                                                 
Interactive Elixir (1.3.4) - press Ctrl+C to exit (type h() ENTER for help)  
iex(1)>                                                                      
```

### cmd
                                                                         
```sh
C:\Users\sameeri>iex
Eshell V8.1  (abort with ^G)
Interactive Elixir (1.3.4) - press Ctrl+C to exit (type h() ENTER for help)
iex(1)>
```

That's what I see in my shells.

Anyway, everyone, everywhere describes how to quit the shell. 

* `Ctrl + c` twice to quit
* `Ctrl + g` and select `a`

And if you do `Ctrl+c` once you will see the break menu as

```sh
BREAK: (a)bort (c)ontinue (p)roc info (i)nfo (l)oaded
       (v)ersion (k)ill (D)b-tables (d)istribution
```

That's neat. I want to see that.

The `a`, `c`, `k` and `v` options are of little interest to me. At this point of time.

I want to see what happens when i select the options

`p`, `l`, `D`, `d`

But my shells do not show the break menu.

It does not co-operate.

Why?

Why does `elixir` not like me?

Why no LOVE?

### Problem with Windows?

And i have beating my head. Against the wall. WTF?

Trying to get to the bottom of this, i frantically searched for any help.

I have been thinking and have the opinion that this must be a [Windows issue]().

And hence my search strategy was : `Ctrl + c not working on Windows + elixir`

### chcp

https://groups.google.com/forum/#!msg/elixir-lang-talk/C6YrOKQ81PI/E259LknKDAAJ is the only thing that could shed light on my issue.

And the [issue](https://github.com/elixir-lang/elixir/issues/1852)

Jose says change the `chcp code` to `65001`.

So i researched the command [chcp](https://technet.microsoft.com/en-us/library/bb490874.aspx).

And then the [code page 65001](https://msdn.microsoft.com/en-us/library/windows/desktop/dd317756(v=vs.85).aspx)

I tried changing the code page, but i cannot see the `break menu`. Yet.

### werl

In the elixir-lang docs, it is mentioned that windows users need to run iex with the `--werl` switch.

And i had done that. In the past.

The interface is inside and a GUI and i told myself - "I will just use the shell..."

Anyway hoping to find some hidden magic inside the werl, i ran it once again.

And - Ctrl + c.

It won't respond.

Holly!!

I used all the Ctrl- key combinations.



