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

I have been thinking and have the opinion that this must be a [Windows issue](Windows---Aghhhh).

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

The `Ctrl + i` listed some interesting things.

```sh
iex(1)> 
!/1                           !=/2                          
!==/2                         %/2                           
%{}/1                         &&/2                          
&/1                           */2                           
++/2                          +/1                           
+/2                           --/2                          
-/1                           -/2                           
../2                          ./2                           
//2                           ::/2                          
</2                           <<>>/1                        
<=/2                          <>/2                          
=/2                           ==/2                          
===/2                         =~/2                          
>/2                           >=/2                          
@/1                           ^/1                           
__CALLER__/0                  __DIR__/0                     
__ENV__/0                     __MODULE__/0                  
__aliases__/1                 __block__/1                   
abs/1                         alias!/1                      
alias/2                       and/2                         
apply/2                       apply/3                       
b/1                           binary_part/3                 
binding/0                     binding/1                     
bit_size/1                    byte_size/1                   
c/1                           c/2                           
case/2                        cd/1                          
clear/0                       cond/1                        
def/1                         def/2                         
defdelegate/2                 defexception/1                
defimpl/2                     defimpl/3                     
defmacro/1                    defmacro/2                    
defmacrop/1                   defmacrop/2                   
defmodule/2                   defoverridable/1              
defp/1                        defp/2                        
defprotocol/2                 defstruct/1                   
destructure/2                 div/2                         
elem/2                        exit/1                        
flush/0                       fn/1                          
for/1                         function_exported?/3          
get_and_update_in/2           get_and_update_in/3           
get_in/2                      h/0                           
h/1                           hd/1                          
i/1                           if/2                          
import/2                      import_file/1                 
import_file/2                 import_file_if_available/1    
import_if_available/1         import_if_available/2         
in/2                          inspect/1                     
inspect/2                     is_atom/1                     
is_binary/1                   is_bitstring/1                
is_boolean/1                  is_float/1                    
is_function/1                 is_function/2                 
is_integer/1                  is_list/1                     
is_map/1                      is_nil/1                      
is_number/1                   is_pid/1                      
is_port/1                     is_reference/1                
is_tuple/1                    l/1                           
length/1                      ls/0                          
ls/1                          macro_exported?/3             
make_ref/0                    map_size/1                    
match?/2                      max/2                         
min/2                         nl/1                          
nl/2                          node/0                        
node/1                        not/1                         
or/2                          pid/1                         
pid/3                         pop_in/1                      
pop_in/2                      put_elem/3                    
put_in/2                      put_in/3                      
pwd/0                         quote/2                       
r/1                           raise/1                       
raise/2                       receive/1                     
recompile/0                   rem/2                         
require/2                     reraise/2     
reraise/3                     respawn/0                     
round/1                       s/1                           
self/0                        send/2                        
sigil_C/2                     sigil_D/2                     
sigil_N/2                     sigil_R/2                     
sigil_S/2                     sigil_T/2                     
sigil_W/2                     sigil_c/2                     
sigil_r/2                     sigil_s/2                     
sigil_w/2                     spawn/1                       
spawn/3                       spawn_link/1                  
spawn_link/3                  spawn_monitor/1               
spawn_monitor/3               struct!/1                     
struct!/2                     struct/1                      
struct/2                      super/1                       
t/1                           throw/1                       
tl/1                          to_charlist/1                 
to_string/1                   trunc/1                       
try/1                         tuple_size/1                  
unless/2                      unquote/1                     
unquote_splicing/1            update_in/2                   
update_in/3                   use/1                         
use/2                         v/0                           
v/1                           var!/1                        
var!/2                        with/1                        
{}/1                          |>/2                          
||/2                          
            
```

Neato!

At least that made me happy.

### werl man pages - Aha!

Then i said, may be we need to read the docs.
http://erlang.org/doc/man/werl.html

And inside here, I have the `Ctrl + break` combination listed out.

I have been so used to `Ctrl + c` that i forgot about this combination.

Anyways the magical use of this key combination brought me the `break menu` and i was in tears. Just kidding.

``` Break menu - `p` option

Finally i could run my commands at the break menu.

I start with the `p` option.

I just want to see.

And boom!

Text scrolls by.

Its some sci-fi movie in here.

```sh
Number of heap fragments: 0
Heap fragment data: 0
Link list: [#Port<0.605>, <0.49.0>, <0.48.0>]
Dictionary: [{current_group,<0.49.0>},{eof,false}]
Reductions: 406
Stack+heap: 233
OldHeap: 376
Heap unused: 170
OldHeap unused: 211
Memory: 5824
Stack dump:
Program counter: 0x0000000008948db0 (user_drv:server_loop/6 + 120)
CP: 0x0000000000000000 (invalid)
arity = 0

0x00000000028543f0 Return addr 0x000007feea380d88 (<terminate process normally>)
y(0)     {false,{[],[]}}
y(1)     {2,1,<0.49.0>,[{0,<0.48.0>,{}},{1,<0.49.0>,{erlang,apply,[#Fun<Elixir.IEx.CLI.1.81644508>,[]]}}]}
y(2)     <0.48.0>
y(3)     <0.49.0>
y(4)     #Port<0.605>
y(5)     #Port<0.605>
y(6)     {[],[]}
y(7)     false
Internal State: ACT_PRIO_NORMAL | USR_PRIO_NORMAL | PRQ_PRIO_NORMAL | TRAP_EXIT | ON_HEAP_MSGQ
=proc:<0.48.0>
State: Waiting
Name: user
Spawned as: group:server/3
Spawned by: <0.47.0>
Started: Thu May 11 13:05:26 2017
Message queue length: 0
Number of heap fragments: 0
Heap fragment data: 0
Link list: [<0.30.0>, <0.47.0>, <0.46.0>]
Dictionary: [{line_buffer,[]},{kill_buffer,[]},{read_mode,binary},{expand_fun,#Fun<group.0.15526563>},{user_drv,<0.47.0>},{echo,true}]
Reductions: 72
Stack+heap: 233
OldHeap: 0
Heap unused: 112
OldHeap unused: 0
Memory: 2816
Stack dump:
Program counter: 0x00000000089510f0 (group:server_loop/3 + 40)
CP: 0x0000000000000000 (invalid)
arity = 0

0x0000000002853108 Return addr 0x000007feea380d88 (<terminate process normally>)
y(0)     []
y(1)     undefined
y(2)     <0.47.0>
Internal State: ACT_PRIO_NORMAL | USR_PRIO_NORMAL | PRQ_PRIO_NORMAL | TRAP_EXIT | ON_HEAP_MSGQ
=proc:<0.49.0>
State: Waiting
Spawned as: group:server/3
Spawned by: <0.47.0>
Started: Thu May 11 13:05:26 2017
Message queue length: 0
Number of heap fragments: 0
Heap fragment data: 0
Link list: [<0.50.0>, <0.47.0>, {from,<0.80.0>,#Ref<0.0.4.152>}]
Dictionary: [{line_buffer,[]},{kill_buffer,[]},{shell,<0.50.0>},{read_mode,binary},{expand_fun,#Fun<Elixir.IEx.Autocomplete.expand.1>},{user_drv,<0.47.0>},{echo,true}]
Reductions: 264
Stack+heap: 376
OldHeap: 610
Heap unused: 218
OldHeap unused: 595
Memory: 8872
Stack dump:
Program counter: 0x0000000008956dd0 (group:more_data/5 + 104)
CP: 0x0000000000000000 (invalid)
arity = 0

0x0000000007cc8600 Return addr 0x0000000008954938 (group:get_chars_loop/8 + 200)
y(0)     []
y(1)     infinity
y(2)     unicode
y(3)     {stack,[],{},[]}
y(4)     <0.47.0>
y(5)     {line,"iex(1)> ",{[],[]},none}
y(6)     more_chars

0x0000000007cc8640 Return addr 0x0000000008951d48 (group:io_request/5 + 112)
y(0)     unicode
y(1)     start
y(2)     <0.47.0>
y(3)     []
y(4)     collect_line
y(5)     io_lib
y(6)     "iex(1)> "

0x0000000007cc8680 Return addr 0x00000000089515c0 (group:server_loop/3 + 1272)
y(0)     <0.80.0>
y(1)     #Ref<0.0.4.152>

0x0000000007cc8698 Return addr 0x000007feea380d88 (<terminate process normally>)
y(0)     <0.50.0>
y(1)     <0.47.0>
Internal State: ACT_PRIO_NORMAL | USR_PRIO_NORMAL | PRQ_PRIO_NORMAL | TRAP_EXIT | ON_HEAP_MSGQ
=proc:<0.50.0>
State: Waiting
Spawned as: erlang:apply/2
Spawned by: <0.49.0>
Started: Thu May 11 13:05:26 2017
Message queue length: 0
Number of heap fragments: 0
Heap fragment data: 0
Link list: [<0.49.0>, {to,<0.79.0>,#Ref<0.0.4.138>}]
Dictionary: [{evaluator,<0.79.0>}]
Reductions: 226
Stack+heap: 233
OldHeap: 376
Heap unused: 57
OldHeap unused: 367
Memory: 5816
Stack dump:
Program counter: 0x0000000008e93aa0 ('Elixir.IEx.Server':wait_input/4 + 48)
CP: 0x0000000000000000 (invalid)
arity = 0

0x000000000284c9b0 Return addr 0x000007feea380d88 (<terminate process normally>)
y(0)     <0.80.0>
y(1)     #Ref<0.0.4.138>
y(2)     <0.79.0>
y(3)     #{'__struct__'=>'Elixir.IEx.State',cache=>[],counter=>1,prefix=><<"iex">>}
Internal State: ACT_PRIO_NORMAL | USR_PRIO_NORMAL | PRQ_PRIO_NORMAL | ON_HEAP_MSGQ
=proc:<0.51.0>
State: Waiting
Spawned as: proc_lib:init_p/5
Spawned by: <0.35.0>
Started: Thu May 11 13:05:26 2017
Message queue length: 0
Number of heap fragments: 0
Heap fragment data: 0
Link list: [<0.35.0>]
Dictionary: [{'$ancestors',[kernel_sup,<0.34.0>]},{'$initial_call',{kernel_config,init,1}}]
Reductions: 282
Stack+heap: 233
OldHeap: 0
Heap unused: 164
OldHeap unused: 0
Memory: 2736
Stack dump:
Program counter: 0x0000000002493e50 (gen_server:loop/6 + 232)
CP: 0x0000000000000000 (invalid)
arity = 0

0x00000000028559e0 Return addr 0x0000000002666198 (proc_lib:init_p_do_apply/3 + 56)
y(0)     []
y(1)     infinity
y(2)     kernel_config
y(3)     []
y(4)     <0.51.0>
y(5)     <0.35.0>

0x0000000002855a18 Return addr 0x000007feea380d88 (<terminate process normally>)
y(0)     Catch 0x00000000026661b8 (proc_lib:init_p_do_apply/3 + 88)
Internal State: ACT_PRIO_NORMAL | USR_PRIO_NORMAL | PRQ_PRIO_NORMAL | TRAP_EXIT | ON_HEAP_MSGQ
=proc:<0.52.0>
State: Waiting
Name: kernel_safe_sup
Spawned as: proc_lib:init_p/5
Spawned by: <0.35.0>
Started: Thu May 11 13:05:26 2017
Message queue length: 0
Number of heap fragments: 0
Heap fragment data: 0
Link list: [<0.35.0>]
Dictionary: [{'$ancestors',[kernel_sup,<0.34.0>]},{'$initial_call',{supervisor,kernel,1}}]
Reductions: 56
Stack+heap: 233
OldHeap: 0
Heap unused: 74
OldHeap unused: 0
Memory: 2736
Stack dump:
Program counter: 0x0000000002493e50 (gen_server:loop/6 + 232)
CP: 0x0000000000000000 (invalid)
arity = 0

0x0000000002854b40 Return addr 0x0000000002666198 (proc_lib:init_p_do_apply/3 + 56)
y(0)     []
y(1)     infinity
y(2)     supervisor
y(3)     {state,{local,kernel_safe_sup},one_for_one,[],undefined,4,3600,[],0,kernel,safe}
y(4)     kernel_safe_sup
y(5)     <0.35.0>

0x0000000002854b78 Return addr 0x000007feea380d88 (<terminate process normally>)
y(0)     Catch 0x00000000026661b8 (proc_lib:init_p_do_apply/3 + 88)
Internal State: ACT_PRIO_NORMAL | USR_PRIO_NORMAL | PRQ_PRIO_NORMAL | TRAP_EXIT | ON_HEAP_MSGQ
=proc:<0.58.0>
State: Waiting
Spawned as: proc_lib:init_p/5
Spawned by: <0.57.0>
Started: Thu May 11 13:05:26 2017
Message queue length: 0
Number of heap fragments: 0
Heap fragment data: 0
Link list: [<0.59.0>, <0.31.0>]
Dictionary: [{'$ancestors',[<0.57.0>]},{'$initial_call',{application_master,init,4}}]
Reductions: 25
Stack+heap: 610
OldHeap: 0
Heap unused: 69
OldHeap unused: 0
Memory: 5792
Stack dump:
Program counter: 0x00000000025bbd10 (application_master:main_loop/2 + 48)
CP: 0x0000000000000000 (invalid)
arity = 0

0x0000000002848360 Return addr 0x0000000002666198 (proc_lib:init_p_do_apply/3 + 56)
y(0)     []
y(1)     {state,<0.59.0>,{appl_data,elixir,[elixir_config,elixir_code_server],undefined,{elixir,[]},['Elixir.Access','Elixir.Agent','Elixir.Agent.Server','Elixir.Application','Elixir.ArgumentError','Elixir.ArithmeticError','Elixir.Atom','Elixir.BadArityError','Elixir.BadFunctionError','Elixir.BadMapError','Elixir.BadStructError','Elixir.Base','Elixir.Behaviour','Elixir.Bitwise','Elixir.Calendar','Elixir.Calendar.ISO','Elixir.CaseClauseError','Elixir.Code','Elixir.Code.LoadError','Elixir.Collectable','Elixir.Collectable.BitString','Elixir.Collectable.File.Stream','Elixir.Collectable.HashDict','Elixir.Collectable.HashSet','Elixir.Collectable.IO.Stream','Elixir.Collectable.List','Elixir.Collectable.Map','Elixir.Collectable.MapSet','Elixir.CompileError','Elixir.CondClauseError','Elixir.Date','Elixir.DateTime','Elixir.Dict','Elixir.Enum','Elixir.Enum.EmptyError','Elixir.Enum.OutOfBoundsError','Elixir.Enumerable','Elixir.Enumerable.File.Stream','Elixir.Enumerable.Function','Elixir.Enumerable.GenEvent.Stream','Elixir.Enumerable.HashDict','Elixir.Enumerable.HashSet','Elixir.Enumerable.IO.Stream','Elixir.Enumerable.List','Elixir.Enumerable.Map','Elixir.Enumerable.MapSet','Elixir.Enumerable.Range','Elixir.Enumerable.Stream','Elixir.ErlangError','Elixir.Exception','Elixir.File','Elixir.File.CopyError','Elixir.File.Error','Elixir.File.Stat','Elixir.File.Stream','Elixir.Float','Elixir.FunctionClauseError','Elixir.GenEvent','Elixir.GenEvent.Stream','Elixir.GenServer','Elixir.HashDict','Elixir.HashSet','Elixir.IO','Elixir.IO.ANSI','Elixir.IO.ANSI.Docs','Elixir.IO.ANSI.Sequence','Elixir.IO.Stream','Elixir.IO.StreamError','Elixir.Inspect','Elixir.Inspect.Algebra','Elixir.Inspect.Any','Elixir.Inspect.Atom','Elixir.Inspect.BitString','Elixir.Inspect.Date','Elixir.Inspect.Error','Elixir.Inspect.Float','Elixir.Inspect.Function','Elixir.Inspect.HashDict','Elixir.Inspect.HashSet','Elixir.Inspect.Integer','Elixir.Inspect.List','Elixir.Inspect.Map','Elixir.Inspect.MapSet','Elixir.Inspect.NaiveDateTime','Elixir.Inspect.Opts','Elixir.Inspect.PID','Elixir.Inspect.Port','Elixir.Inspect.Range','Elixir.Inspect.Reference','Elixir.Inspect.Regex','Elixir.Inspect.Stream','Elixir.Inspect.Time','Elixir.Inspect.Tuple','Elixir.Inspect.Version','Elixir.Inspect.Version.Requirement','Elixir.Integer','Elixir.Kernel','Elixir.Kernel.CLI','Elixir.Kernel.ErrorHandler','Elixir.Kernel.LexicalTracker','Elixir.Kernel.ParallelCompiler','Elixir.Kernel.ParallelRequire','Elixir.Kernel.SpecialForms','Elixir.Kernel.Typespec','Elixir.Kernel.Utils','Elixir.KeyError','Elixir.Keyword','Elixir.List','Elixir.List.Chars','Elixir.List.Chars.Atom','Elixir.List.Chars.BitString','Elixir.List.Chars.Float','Elixir.List.Chars.Integer','Elixir.List.Chars.List','Elixir.Macro','Elixir.Macro.Env','Elixir.Map','Elixir.MapSet','Elixir.MatchError','Elixir.Module','Elixir.Module.LocalsTracker','Elixir.NaiveDateTime','Elixir.Node','Elixir.OptionParser','Elixir.OptionParser.ParseError','Elixir.Path','Elixir.Path.Wildcard','Elixir.Port','Elixir.Process','Elixir.Protocol','Elixir.Protocol.UndefinedError','Elixir.Range','Elixir.Record','Elixir.Record.Extractor','Elixir.Regex','Elixir.Regex.CompileError','Elixir.RuntimeError','Elixir.Set','Elixir.Stream','Elixir.Stream.Reducers','Elixir.String','Elixir.String.Break','Elixir.String.Casing','Elixir.String.Chars','Elixir.String.Chars.Atom','Elixir.String.Chars.BitString','Elixir.String.Chars.Date','Elixir.String.Chars.DateTime','Elixir.String.Chars.Float','Elixir.String.Chars.Integer','Elixir.String.Chars.List','Elixir.String.Chars.NaiveDateTime','Elixir.String.Chars.Time','Elixir.String.Chars.URI','Elixir.String.Chars.Version','Elixir.String.Chars.Version.Requirement','Elixir.String.Normalizer','Elixir.String.Unicode','Elixir.StringIO','Elixir.Supervisor','Elixir.Supervisor.Default','Elixir.Supervisor.Spec','Elixir.SyntaxError','Elixir.System','Elixir.SystemLimitError','Elixir.Task','Elixir.Task.Supervised','Elixir.Task.Supervisor','Elixir.Time','Elixir.TokenMissingError','Elixir.TryClauseError','Elixir.Tuple','Elixir.URI','Elixir.UndefinedFunctionError','Elixir.UnicodeConversionError','Elixir.Version','Elixir.Version.InvalidRequirementError','Elixir.Version.InvalidVersionError','Elixir.Version.Parser','Elixir.Version.Parser.DSL','Elixir.Version.Requirement','Elixir.WithClauseError',elixir,elixir_aliases,elixir_bitstring,elixir_bootstrap,elixir_clauses,elixir_code_server,elixir_compiler,elixir_config,elixir_def,elixir_def_defaults,elixir_def_overridable,elixir_dispatch,elixir_env,elixir_errors,elixir_exp,elixir_exp_clauses,elixir_fn,elixir_for,elixir_import,elixir_interpolation,elixir_lexical,elixir_locals,elixir_map,elixir_module,elixir_parser,elixir_quote,elixir_rewrite,elixir_scope,elixir_sup,elixir_tokenizer,elixir_translator,elixir_try,elixir_utils,elixir_with],[],infinity,infinity},[],0,<0.48.0>,[]}
y(2)     <0.31.0>

0x0000000002848380 Return addr 0x000007feea380d88 (<terminate process normally>)
y(0)     Catch 0x00000000026661b8 (proc_lib:init_p_do_apply/3 + 88)
Internal State: ACT_PRIO_NORMAL | USR_PRIO_NORMAL | PRQ_PRIO_NORMAL | TRAP_EXIT | ON_HEAP_MSGQ
=proc:<0.59.0>
State: Waiting
Spawned as: application_master:start_it/4
Spawned by: <0.58.0>
Started: Thu May 11 13:05:26 2017
Message queue length: 0
Number of heap fragments: 0
Heap fragment data: 0
Link list: [<0.60.0>, <0.58.0>]
Reductions: 116
Stack+heap: 233
OldHeap: 0
Heap unused: 99
OldHeap unused: 0
Memory: 2688
Stack dump:
Program counter: 0x00000000025be128 (application_master:loop_it/4 + 48)
CP: 0x0000000000000000 (invalid)
arity = 0

0x00000000028552b0 Return addr 0x000007feea380d88 (<terminate process normally>)
y(0)     elixir_config
y(1)     elixir
y(2)     <0.60.0>
y(3)     <0.58.0>
Internal State: ACT_PRIO_NORMAL | USR_PRIO_NORMAL | PRQ_PRIO_NORMAL | TRAP_EXIT | ON_HEAP_MSGQ
=proc:<0.60.0>
State: Waiting
Name: elixir_sup
Spawned as: proc_lib:init_p/5
Spawned by: <0.59.0>
Started: Thu May 11 13:05:26 2017
Message queue length: 0
Number of heap fragments: 0
Heap fragment data: 0
Link list: [<0.59.0>, <0.62.0>, <0.61.0>]
Dictionary: [{'$ancestors',[<0.59.0>]},{'$initial_call',{supervisor,elixir_sup,1}}]
Reductions: 164
Stack+heap: 233
OldHeap: 376
Heap unused: 85
OldHeap unused: 337
Memory: 5824
Stack dump:
Program counter: 0x0000000002493e50 (gen_server:loop/6 + 232)
CP: 0x0000000000000000 (invalid)
arity = 0

0x000000000284b3a0 Return addr 0x0000000002666198 (proc_lib:init_p_do_apply/3 + 56)
y(0)     []
y(1)     infinity
y(2)     supervisor
y(3)     {state,{local,elixir_sup},one_for_one,[{child,<0.62.0>,elixir_code_server,{elixir_code_server,start_link,[]},permanent,2000,worker,[elixir_code_server]},{child,<0.61.0>,elixir_config,{elixir_config,start_link,[]},permanent,2000,worker,[elixir_config]}],undefined,3,10,[],0,elixir_sup,ok}
y(4)     elixir_sup
y(5)     <0.59.0>

0x000000000284b3d8 Return addr 0x000007feea380d88 (<terminate process normally>)
y(0)     Catch 0x00000000026661b8 (proc_lib:init_p_do_apply/3 + 88)
Internal State: ACT_PRIO_NORMAL | USR_PRIO_NORMAL | PRQ_PRIO_NORMAL | TRAP_EXIT | ON_HEAP_MSGQ
=proc:<0.61.0>
State: Waiting
Name: elixir_config
Spawned as: proc_lib:init_p/5
Spawned by: <0.60.0>
Started: Thu May 11 13:05:26 2017
Message queue length: 0
Number of heap fragments: 0
Heap fragment data: 0
Link list: [<0.60.0>]
Dictionary: [{'$ancestors',[elixir_sup,<0.59.0>]},{'$initial_call',{elixir_config,init,1}}]
Reductions: 28
Stack+heap: 233
OldHeap: 0
Heap unused: 155
OldHeap unused: 0
Memory: 2736
Stack dump:
Program counter: 0x0000000002493e50 (gen_server:loop/6 + 232)
CP: 0x0000000000000000 (invalid)
arity = 0

0x000000000285c9c0 Return addr 0x0000000002666198 (proc_lib:init_p_do_apply/3 + 56)
y(0)     []
y(1)     infinity
y(2)     elixir_config
y(3)     elixir_config
y(4)     elixir_config
y(5)     <0.60.0>

0x000000000285c9f8 Return addr 0x000007feea380d88 (<terminate process normally>)
y(0)     Catch 0x00000000026661b8 (proc_lib:init_p_do_apply/3 + 88)
Internal State: ACT_PRIO_NORMAL | USR_PRIO_NORMAL | PRQ_PRIO_NORMAL | ON_HEAP_MSGQ
=proc:<0.62.0>
State: Waiting
Name: elixir_code_server
Spawned as: proc_lib:init_p/5
Spawned by: <0.60.0>
Started: Thu May 11 13:05:26 2017
Message queue length: 0
Number of heap fragments: 0
Heap fragment data: 0
Link list: [<0.60.0>]
Dictionary: [{'$ancestors',[elixir_sup,<0.59.0>]},{'$initial_call',{elixir_code_server,init,1}}]
Reductions: 26
Stack+heap: 233
OldHeap: 0
Heap unused: 169
OldHeap unused: 0
Memory: 2736
Stack dump:
Program counter: 0x0000000002493e50 (gen_server:loop/6 + 232)
CP: 0x0000000000000000 (invalid)
arity = 0

0x0000000002848aa0 Return addr 0x0000000002666198 (proc_lib:init_p_do_apply/3 + 56)
y(0)     []
y(1)     infinity
y(2)     elixir_code_server
y(3)     {elixir_code_server,#{},{[],0},#{},#{}}
y(4)     elixir_code_server
y(5)     <0.60.0>

0x0000000002848ad8 Return addr 0x000007feea380d88 (<terminate process normally>)
y(0)     Catch 0x00000000026661b8 (proc_lib:init_p_do_apply/3 + 88)
Internal State: ACT_PRIO_NORMAL | USR_PRIO_NORMAL | PRQ_PRIO_NORMAL | ON_HEAP_MSGQ
=proc:<0.64.0>
State: Waiting
Spawned as: proc_lib:init_p/5
Spawned by: <0.63.0>
Started: Thu May 11 13:05:26 2017
Message queue length: 0
Number of heap fragments: 0
Heap fragment data: 0
Link list: [<0.65.0>, <0.31.0>]
Dictionary: [{'$ancestors',[<0.63.0>]},{'$initial_call',{application_master,init,4}}]
Reductions: 23
Stack+heap: 233
OldHeap: 0
Heap unused: 85
OldHeap unused: 0
Memory: 2776
Stack dump:
Program counter: 0x00000000025bbd10 (application_master:main_loop/2 + 48)
CP: 0x0000000000000000 (invalid)
arity = 0

0x000000000285be08 Return addr 0x0000000002666198 (proc_lib:init_p_do_apply/3 + 56)
y(0)     []
y(1)     {state,<0.65.0>,{appl_data,iex,['Elixir.IEx.Supervisor','Elixir.IEx.Config'],undefined,{'Elixir.IEx.App',[]},['Elixir.IEx','Elixir.IEx.App','Elixir.IEx.Autocomplete','Elixir.IEx.CLI','Elixir.IEx.Config','Elixir.IEx.Evaluator','Elixir.IEx.Helpers','Elixir.IEx.History','Elixir.IEx.History.State','Elixir.IEx.Info','Elixir.IEx.Info.Any','Elixir.IEx.Info.Atom','Elixir.IEx.Info.BitString','Elixir.IEx.Info.Float','Elixir.IEx.Info.Function','Elixir.IEx.Info.Integer','Elixir.IEx.Info.List','Elixir.IEx.Info.Map','Elixir.IEx.Info.PID','Elixir.IEx.Info.Port','Elixir.IEx.Info.Reference','Elixir.IEx.Info.Tuple','Elixir.IEx.Introspection','Elixir.IEx.Remsh','Elixir.IEx.Server','Elixir.IEx.State'],[],infinity,infinity},[],0,<0.48.0>,[]}
y(2)     <0.31.0>

0x000000000285be28 Return addr 0x000007feea380d88 (<terminate process normally>)
y(0)     Catch 0x00000000026661b8 (proc_lib:init_p_do_apply/3 + 88)
Internal State: ACT_PRIO_NORMAL | USR_PRIO_NORMAL | PRQ_PRIO_NORMAL | TRAP_EXIT | ON_HEAP_MSGQ
=proc:<0.65.0>
State: Waiting
Spawned as: application_master:start_it/4
Spawned by: <0.64.0>
Started: Thu May 11 13:05:26 2017
Message queue length: 0
Number of heap fragments: 0
Heap fragment data: 0
Link list: [<0.66.0>Heap unused: 143
OldHeap unused: 312
Memory: 5784
Stack dump:
Program counter: 0x0000000002493e50 (gen_server:loop/6 + 232)
CP: 0x0000000000000000 (invalid)
arity = 0

0x0000000002841380 Return addr 0x0000000002666198 (proc_lib:init_p_do_apply/3 + 56)
y(0)     []
y(1)     infinity
y(2)     supervisor
y(3)     {state,{local,'Elixir.IEx.Supervisor'},one_for_one,[{child,<0.67.0>,'Elixir.IEx.Config',{'Elixir.IEx.Config',start_link,[]},permanent,5000,worker,['Elixir.IEx.Config']}],undefined,3,5,[],0,'Elixir.Supervisor.Default',{ok,{{one_for_one,3,5},[{'Elixir.IEx.Config',{'Elixir.IEx.Config',start_link,[]},permanent,5000,worker,['Elixir.IEx.Config']}]}}}
y(4)     'Elixir.IEx.Supervisor'
y(5)     <0.65.0>

0x00000000028413b8 Return addr 0x000007feea380d88 (<terminate process normally>)
y(0)     Catch 0x00000000026661b8 (proc_lib:init_p_do_apply/3 + 88)
Internal State: ACT_PRIO_NORMAL | USR_PRIO_NORMAL | PRQ_PRIO_NORMAL | TRAP_EXIT | ON_HEAP_MSGQ
=proc:<0.67.0>
State: Waiting
Name: 'Elixir.IEx.Config'
Spawned as: proc_lib:init_p/5
Spawned by: <0.66.0>
Started: Thu May 11 13:05:26 2017
Message queue length: 0
Number of heap fragments: 0
Heap fragment data: 0
Link list: [<0.66.0>]
Dictionary: [{'$ancestors',['Elixir.IEx.Supervisor',<0.65.0>]},{'$initial_call',{'Elixir.IEx.Config',init,1}}]
Reductions: 48
Stack+heap: 233
OldHeap: 0
Heap unused: 131
OldHeap unused: 0
Memory: 2736
Stack dump:
Program counter: 0x0000000002493e50 (gen_server:loop/6 + 232)
CP: 0x0000000000000000 (invalid)
arity = 0

0x000000000284baf0 Return addr 0x0000000002666198 (proc_lib:init_p_do_apply/3 + 56)
y(0)     []
y(1)     infinity
y(2)     'Elixir.Agent.Server'
y(3)     'Elixir.IEx.Config'
y(4)     'Elixir.IEx.Config'
y(5)     <0.66.0>

0x000000000284bb28 Return addr 0x000007feea380d88 (<terminate process normally>)
y(0)     Catch 0x00000000026661b8 (proc_lib:init_p_do_apply/3 + 88)
Internal State: ACT_PRIO_NORMAL | USR_PRIO_NORMAL | PRQ_PRIO_NORMAL | ON_HEAP_MSGQ
=proc:<0.70.0>
State: Waiting
Spawned as: proc_lib:init_p/5
Spawned by: <0.69.0>
Started: Thu May 11 13:05:26 2017
Message queue length: 0
Number of heap fragments: 0
Heap fragment data: 0
Link list: [<0.71.0>, <0.31.0>]
Dictionary: [{'$ancestors',[<0.69.0>]},{'$initial_call',{application_master,init,4}}]
Reductions: 23
Stack+heap: 233
OldHeap: 0
Heap unused: 117
OldHeap unused: 0
Memory: 2776
Stack dump:
Program counter: 0x00000000025bbd10 (application_master:main_loop/2 + 48)
CP: 0x0000000000000000 (invalid)
arity = 0

0x000000000285b6b8 Return addr 0x0000000002666198 (proc_lib:init_p_do_apply/3 + 56)
y(0)     []
y(1)     {state,<0.71.0>,{appl_data,logger,['Elixir.Logger','Elixir.Logger.Supervisor','Elixir.Logger.Watcher'],undefined,{'Elixir.Logger.App',[]},['Elixir.Logger','Elixir.Logger.App','Elixir.Logger.Backends.Console','Elixir.Logger.Config','Elixir.Logger.ErrorHandler','Elixir.Logger.Formatter','Elixir.Logger.Translator','Elixir.Logger.Utils','Elixir.Logger.Watcher'],[],infinity,infinity},[],0,<0.48.0>,[]}
y(2)     <0.31.0>

0x000000000285b6d8 Return addr 0x000007feea380d88 (<terminate process normally>)
y(0)     Catch 0x00000000026661b8 (proc_lib:init_p_do_apply/3 + 88)
Internal State: ACT_PRIO_NORMAL | USR_PRIO_NORMAL | PRQ_PRIO_NORMAL | TRAP_EXIT | ON_HEAP_MSGQ
=proc:<0.71.0>
State: Waiting
Spawned as: application_master:start_it/4
Spawned by: <0.70.0>
Started: Thu May 11 13:05:26 2017
Message queue length: 0
Number of heap fragments: 0
Heap fragment data: 0
Link list: [<0.72.0>, <0.70.0>]
Reductions: 210
Stack+heap: 376
OldHeap: 0
Heap unused: 121
OldHeap unused: 0
Memory: 3832
Stack dump:
Program counter: 0x00000000025be128 (application_master:loop_it/4 + 48)
CP: 0x0000000000000000 (invalid)
arity = 0

0x0000000002844598 Return addr 0x000007feea380d88 (<terminate process normally>)
y(0)     'Elixir.Logger.Config'
y(1)     'Elixir.Logger.App'
y(2)     <0.72.0>
y(3)     <0.70.0>
Internal State: ACT_PRIO_NORMAL | USR_PRIO_NORMAL | PRQ_PRIO_NORMAL | TRAP_EXIT | ON_HEAP_MSGQ
=proc:<0.72.0>
State: Waiting
Name: 'Elixir.Logger.Supervisor'
Spawned as: proc_lib:init_p/5
Spawned by: <0.71.0>
Started: Thu May 11 13:05:26 2017
Message queue length: 0
Number of heap fragments: 0
Heap fragment data: 0
Link list: [<0.71.0>, <0.74.0>, <0.77.0>, <0.75.0>, <0.73.0>]
Dictionary: [{'$ancestors',[<0.71.0>]},{'$initial_call',{supervisor,'Elixir.Supervisor.Default',1}}]
Reductions: 372
Stack+heap: 610
OldHeap: 610
Heap unused: 434
OldHeap unused: 472
Memory: 10792
Stack dump:
Program counter: 0x0000000002493e50 (gen_server:loop/6 + 232)
CP: 0x0000000000000000 (invalid)
arity = 0

0x0000000007c21788 Return addr 0x0000000002666198 (proc_lib:init_p_do_apply/3 + 56)
y(0)     []
y(1)     infinity
y(2)     supervisor
y(3)     {state,{local,'Elixir.Logger.Supervisor'},rest_for_one,[{child,<0.77.0>,'Elixir.Logger.ErrorHandler',{'Elixir.Logger.Watcher',watcher,[error_logger,'Elixir.Logger.ErrorHandler',{true,false,500},link]},permanent,5000,worker,['Elixir.Logger.Watcher']},{child,<0.75.0>,'Elixir.Logger.Watcher',{'Elixir.Logger.Watcher',start_link,['Elixir.Logger.Config',handlers,[]]},permanent,infinity,supervisor,['Elixir.Logger.Watcher']},{child,<0.74.0>,'Elixir.Logger.Config',{'Elixir.Logger.Watcher',watcher,['Elixir.Logger','Elixir.Logger.Config',[]]},permanent,5000,worker,['Elixir.Logger.Watcher']},{child,<0.73.0>,'Elixir.GenEvent',{'Elixir.GenEvent',start_link,[[{name,'Elixir.Logger'}]]},permanent,5000,worker,dynamic}],undefined,3,5,[],0,'Elixir.Supervisor.Default',{ok,{{rest_for_one,3,5},[{'Elixir.GenEvent',{'Elixir.GenEvent',start_link,[[{name,'Elixir.Logger'}]]},permanent,5000,worker,dynamic},{'Elixir.Logger.Config',{'Elixir.Logger.Watcher',watcher,['Elixir.Logger','Elixir.Logger.Config',[]]},permanent,5000,worker,['Elixir.Logger.Watcher']},{'Elixir.Logger.Watcher',{'Elixir.Logger.Watcher',start_link,['Elixir.Logger.Config',handlers,[]]},permanent,infinity,supervisor,['Elixir.Logger.Watcher']},{'Elixir.Logger.ErrorHandler',{'Elixir.Logger.Watcher',watcher,[error_logger,'Elixir.Logger.ErrorHandler',{true,false,500},link]},permanent,5000,worker,['Elixir.Logger.Watcher']}]}}}
y(4)     'Elixir.Logger.Supervisor'
y(5)     <0.71.0>

0x0000000007c217c0 Return addr 0x000007feea380d88 (<terminate process normally>)
y(0)     Catch 0x00000000026661b8 (proc_lib:init_p_do_apply/3 + 88)
Internal State: ACT_PRIO_NORMAL | USR_PRIO_NORMAL | PRQ_PRIO_NORMAL | TRAP_EXIT | ON_HEAP_MSGQ
=proc:<0.73.0>
State: Waiting
Name: 'Elixir.Logger'
Spawned as: proc_lib:init_p/5
Spawned by: <0.72.0>
Started: Thu May 11 13:05:26 2017
Message queue length: 0
Number of heap fragments: 0
Heap fragment data: 0
Link list: [<0.72.0>, {from,<0.74.0>,#Ref<0.0.4.113>}, {to,<0.74.0>,#Ref<0.0.4.115>}, {to,<0.76.0>,#Ref<0.0.4.120>}, {from,<0.76.0>,#Ref<0.0.4.118>}]
Dictionary: [{'$ancestors',['Elixir.Logger.Supervisor',<0.71.0>]},{'$initial_call',{'Elixir.GenEvent',init_it,6}}]
Reductions: 361
Stack+heap: 376
OldHeap: 376
Heap unused: 63
OldHeap unused: 315
Memory: 7176
Stack dump:
Program counter: 0x0000000008ea5880 ('Elixir.GenEvent':fetch_msg/5 + 48)
CP: 0x0000000000000000 (invalid)
arity = 0

0x0000000007cc6780 Return addr 0x0000000002666198 (proc_lib:init_p_do_apply/3 + 56)
y(0)     false
y(1)     []
y(2)     [{handler,'Elixir.Logger.Backends.Console','Elixir.Logger.Backends.Console',#{'__struct__'=>'Elixir.Logger.Backends.Console',buffer=>[],buffer_size=>0,colors=>#{debug=>cyan,enabled=>false,error=>red,info=>normal,warn=>yellow},device=>user,format=>[<<10>>,time,<<" ">>,metadata,<<"[">>,level,<<"] ">>,levelpad,message,<<10>>],level=>nil,max_buffer=>32,metadata=>[],output=>nil,ref=>nil},<0.76.0>,#Ref<0.0.4.120>},{handler,'Elixir.Logger.Config','Elixir.Logger.Config',#{async_threshold=>15,level=>debug,mode=>async,sync_threshold=>20,translators=>[{'Elixir.Logger.Translator',translate}],truncate=>8096,utc_log=>false},<0.74.0>,#Ref<0.0.4.115>}]
y(3)     'Elixir.Logger'
y(4)     <0.72.0>

0x0000000007cc67b0 Return addr 0x000007feea380d88 (<terminate process normally>)
y(0)     Catch 0x00000000026661b8 (proc_lib:init_p_do_apply/3 + 88)
Internal State: ACT_PRIO_NORMAL | USR_PRIO_NORMAL | PRQ_PRIO_NORMAL | ON_HEAP_MSGQ
=proc:<0.74.0>
State: Waiting
Spawned as: proc_lib:init_p/5
Spawned by: <0.72.0>
Started: Thu May 11 13:05:26 2017
Message queue length: 0
Number of heap fragments: 0
Heap fragment data: 0
Link list: [<0.72.0>, {from,<0.73.0>,#Ref<0.0.4.115>}, {to,{'Elixir.Logger','nonode@nohost'},#Ref<0.0.4.113>}]
Dictionary: [{'$ancestors',['Elixir.Logger.Supervisor',<0.71.0>]},{'$initial_call',{'Elixir.Logger.Watcher',init,1}}]
Reductions: 29
Stack+heap: 233
OldHeap: 0
Heap unused: 142
OldHeap unused: 0
Memory: 2880
Stack dump:
Program counter: 0x0000000002493e50 (gen_server:loop/6 + 232)
CP: 0x0000000000000000 (invalid)
arity = 0

0x0000000002844cd0 Return addr 0x0000000002666198 (proc_lib:init_p_do_apply/3 + 56)
y(0)     []
y(1)     infinity
y(2)     'Elixir.Logger.Watcher'
y(3)     {'Elixir.Logger','Elixir.Logger.Config',#Ref<0.0.4.113>}
y(4)     <0.74.0>
y(5)     <0.72.0>

0x0000000002844d08 Return addr 0x000007feea380d88 (<terminate process normally>)
y(0)     Catch 0x00000000026661b8 (proc_lib:init_p_do_apply/3 + 88)
Internal State: ACT_PRIO_NORMAL | USR_PRIO_NORMAL | PRQ_PRIO_NORMAL | ON_HEAP_MSGQ
=proc:<0.75.0>
State: Waiting
Name: 'Elixir.Logger.Watcher'
Spawned as: proc_lib:init_p/5
Spawned by: <0.72.0>
Started: Thu May 11 13:05:26 2017
Message queue length: 0
Number of heap fragments: 0
Heap fragment data: 0
Link list: [<0.76.0>, <0.72.0>]
Dictionary: [{'$ancestors',['Elixir.Logger.Supervisor',<0.71.0>]},{'$initial_call',{supervisor,'Elixir.Supervisor.Default',1}}]
Reductions: 138
Stack+heap: 376
OldHeap: 376
Heap unused: 315
OldHeap unused: 296
Memory: 6928
Stack dump:
Program counter: 0x0000000002493e50 (gen_server:loop/6 + 232)
CP: 0x0000000000000000 (invalid)
arity = 0

0x0000000007c20468 Return addr 0x0000000002666198 (proc_lib:init_p_do_apply/3 + 56)
y(0)     []
y(1)     infinity
y(2)     supervisor
y(3)     {state,{local,'Elixir.Logger.Watcher'},simple_one_for_one,[{child,undefined,'Elixir.Logger.Watcher',{'Elixir.Logger.Watcher',watcher,[]},transient,5000,worker,['Elixir.Logger.Watcher']}],{dict,{dict,1,16,16,8,80,48,{[],[],[],[],[],[],[],[],[],[],[],[],[],[],[],[]},{{[],[],[],[],[],[],[],[],[],[],[],[],[[<0.76.0>,'Elixir.Logger','Elixir.Logger.Backends.Console',console]],[],[],[]}}}},30,3,[],0,'Elixir.Supervisor.Default',{ok,{{simple_one_for_one,30,3},[{'Elixir.Logger.Watcher',{'Elixir.Logger.Watcher',watcher,[]},transient,5000,worker,['Elixir.Logger.Watcher']}]}}}
y(4)     'Elixir.Logger.Watcher'
y(5)     <0.72.0>

0x0000000007c204a0 Return addr 0x000007feea380d88 (<terminate process normally>)
y(0)     Catch 0x00000000026661b8 (proc_lib:init_p_do_apply/3 + 88)
Internal State: ACT_PRIO_NORMAL | USR_PRIO_NORMAL | PRQ_PRIO_NORMAL | TRAP_EXIT | ON_HEAP_MSGQ
=proc:<0.76.0>
State: Waiting
Spawned as: proc_lib:init_p/5
Spawned by: <0.75.0>
Started: Thu May 11 13:05:26 2017
Message queue length: 0
Number of heap fragments: 0
Heap fragment data: 0
Link list: [<0.75.0>, {from,<0.73.0>,#Ref<0.0.4.120>}, {to,{'Elixir.Logger','nonode@nohost'},#Ref<0.0.4.118>}]
Dictionary: [{'$ancestors',['Elixir.Logger.Watcher','Elixir.Logger.Supervisor',<0.71.0>]},{'$initial_call',{'Elixir.Logger.Watcher',init,1}}]
Reductions: 29
Stack+heap: 233
OldHeap: 0
Heap unused: 140
OldHeap unused: 0
Memory: 2880
Stack dump:
Program counter: 0x0000000002493e50 (gen_server:loop/6 + 232)
CP: 0x0000000000000000 (invalid)
arity = 0

0x00000000028439b0 Return addr 0x0000000002666198 (proc_lib:init_p_do_apply/3 + 56)
y(0)     []
y(1)     infinity
y(2)     'Elixir.Logger.Watcher'
y(3)     {'Elixir.Logger','Elixir.Logger.Backends.Console',#Ref<0.0.4.118>}
y(4)     <0.76.0>
y(5)     <0.75.0>

0x00000000028439e8 Return addr 0x000007feea380d88 (<terminate process normally>)
y(0)     Catch 0x00000000026661b8 (proc_lib:init_p_do_apply/3 + 88)
Internal State: ACT_PRIO_NORMAL | USR_PRIO_NORMAL | PRQ_PRIO_NORMAL | ON_HEAP_MSGQ
=proc:<0.77.0>
State: Waiting
Spawned as: proc_lib:init_p/5
Spawned by: <0.72.0>
Started: Thu May 11 13:05:26 2017
Message queue length: 0
Number of heap fragments: 0
Heap fragment data: 0
Link list: [<0.30.0>, <0.72.0>]
Dictionary: [{'$ancestors',['Elixir.Logger.Supervisor',<0.71.0>]},{'$initial_call',{'Elixir.Logger.Watcher',init,1}}]
Reductions: 28
Stack+heap: 233
OldHeap: 0
Heap unused: 141
OldHeap unused: 0
Memory: 2776
Stack dump:
Program counter: 0x0000000002493e50 (gen_server:loop/6 + 232)
CP: 0x0000000000000000 (invalid)
arity = 0

0x0000000007c007b0 Return addr 0x0000000002666198 (proc_lib:init_p_do_apply/3 + 56)
y(0)     []
y(1)     infinity
y(2)     'Elixir.Logger.Watcher'
y(3)     {error_logger,'Elixir.Logger.ErrorHandler',nil}
y(4)     <0.77.0>
y(5)     <0.72.0>

0x0000000007c007e8 Return addr 0x000007feea380d88 (<terminate process normally>)
y(0)     Catch 0x00000000026661b8 (proc_lib:init_p_do_apply/3 + 88)
Internal State: ACT_PRIO_NORMAL | USR_PRIO_NORMAL | PRQ_PRIO_NORMAL | ON_HEAP_MSGQ
=proc:<0.79.0>
State: Waiting
Spawned as: erlang:apply/2
Spawned by: <0.50.0>
Started: Thu May 11 13:05:26 2017
Message queue length: 0
Number of heap fragments: 0
Heap fragment data: 0
Link list: [{from,<0.50.0>,#Ref<0.0.4.138>}]
Dictionary: []
Reductions: 1002
Stack+heap: 610
OldHeap: 376
Heap unused: 104
OldHeap unused: 204
Memory: 8792
Stack dump:
Program counter: 0x0000000008f27ce0 ('Elixir.IEx.Evaluator':loop/3 + 48)
CP: 0x0000000000000000 (invalid)
arity = 0

0x0000000007cc9980 Return addr 0x0000000008f27838 ('Elixir.IEx.Evaluator':init/3 + 264)
y(0)     []
y(1)     #{binding=>[],env=>#{'__struct__'=>'Elixir.Macro.Env',aliases=>[],context=>nil,context_modules=>[],export_vars=>nil,file=><<"iex">>,function=>nil,functions=>[{'Elixir.IEx.Helpers',[{c,1},{c,2},{cd,1},{clear,0},{flush,0},{h,0},{i,1},{l,1},{ls,0},{ls,1},{nl,1},{nl,2},{pid,1},{pid,3},{pwd,0},{r,1},{recompile,0},{respawn,0},{v,0},{v,1}]},{'Elixir.Kernel',[{'!=',2},{'!==',2},{'*',2},{'+',1},{'+',2},{'++',2},{'-',1},{'-',2},{'--',2},{'/',2},{'<',2},{'<=',2},{'==',2},{'===',2},{'=~',2},{'>',2},{'>=',2},{abs,1},{apply,2},{apply,3},{binary_part,3},{bit_size,1},{byte_size,1},{div,2},{elem,2},{exit,1},{'function_exported?',3},{get_and_update_in,3},{get_in,2},{hd,1},{inspect,1},{inspect,2},{is_atom,1},{is_binary,1},{is_bitstring,1},{is_boolean,1},{is_float,1},{is_function,1},{is_function,2},{is_integer,1},{is_list,1},{is_map,1},{is_number,1},{is_pid,1},{is_port,1},{is_reference,1},{is_tuple,1},{length,1},{'macro_exported?',3},{make_ref,0},{map_size,1},{max,2},{min,2},{node,0},{node,1},{not,1},{pop_in,2},{put_elem,3},{put_in,3},{rem,2},{round,1},{self,0},{send,2},{spawn,1},{spawn,3},{spawn_link,1},{spawn_link,3},{spawn_monitor,1},{spawn_monitor,3},{struct,1},{struct,2},{'struct!',1},{'struct!',2},{throw,1},{tl,1},{trunc,1},{tuple_size,1},{update_in,3}]}],lexical_tracker=>nil,line=>1,macro_aliases=>[],macros=>[{'Elixir.IEx.Helpers',[{b,1},{h,1},{import_file,1},{import_file,2},{import_file_if_available,1},{import_if_available,1},{import_if_available,2},{s,1},{t,1}]},{'Elixir.Kernel',[{'!',1},{'&&',2},{'..',2},{'<>',2},{'@',1},{'alias!',1},{and,2},{binding,0},{binding,1},{def,1},{def,2},{defdelegate,2},{defexception,1},{defimpl,2},{defimpl,3},{defmacro,1},{defmacro,2},{defmacrop,1},{defmacrop,2},{defmodule,2},{defoverridable,1},{defp,1},{defp,2},{defprotocol,2},{defstruct,1},{destructure,2},{get_and_update_in,2},{if,2},{in,2},{is_nil,1},{'match?',2},{or,2},{pop_in,1},{put_in,2},{raise,1},{raise,2},{reraise,2},{reraise,3},{sigil_C,2},{sigil_D,2},{sigil_N,2},{sigil_R,2},{sigil_S,2},{sigil_T,2},{sigil_W,2},{sigil_c,2},{sigil_r,2},{sigil_s,2},{sigil_w,2},{to_char_list,1},{to_charlist,1},{to_string,1},{unless,2},{update_in,2},{use,1},{use,2},{'var!',1},{'var!',2},{'|>',2},{'||',2}]}],module=>nil,requires=>['Elixir.IEx.Helpers','Elixir.Kernel','Elixir.Kernel.Typespec'],vars=>[]},scope=>{elixir_scope,nil,nil,false,false,nil,nil,#{},nil,nil,nil,nil,#{'_'=>0},<<"iex">>}}
y(2)     #{'__struct__'=>'Elixir.IEx.History.State',queue=>{[],[]},size=>0,start=>1}
y(3)     <0.50.0>

0x0000000007cc99a8 Return addr 0x000007feea380d88 (<terminate process normally>)
y(0)     Catch 0x0000000008f27880 ('Elixir.IEx.Evaluator':init/3 + 336)
y(1)     <0.49.0>
y(2)     []
y(3)     []
Internal State: ACT_PRIO_NORMAL | USR_PRIO_NORMAL | PRQ_PRIO_NORMAL | ON_HEAP_MSGQ
=proc:<0.80.0>
State: Waiting
Spawned as: erlang:apply/2
Spawned by: <0.50.0>
Started: Thu May 11 13:05:26 2017
Message queue length: 0
Number of heap fragments: 0
Heap fragment data: 0
Link list: [{to,<0.49.0>,#Ref<0.0.4.152>}]
Reductions: 158
Stack+heap: 233
OldHeap: 0
Heap unused: 162
OldHeap unused: 0
Memory: 2680
Stack dump:
Program counter: 0x0000000008e472d0 (io:execute_request/2 + 288)
CP: 0x0000000000000000 (invalid)
arity = 0

0x000000000285af60 Return addr 0x0000000008e91b80 ('Elixir.IEx.Server':io_get/3 + 128)
y(0)     #Ref<0.0.4.152>
y(1)     <0.49.0>
y(2)     false

0x000000000285af80 Return addr 0x000007feea380d88 (<terminate process normally>)
y(0)     <0.80.0>
y(1)     <0.50.0>
Internal State: ACT_PRIO_NORMAL | USR_PRIO_NORMAL | PRQ_PRIO_NORMAL | ON_HEAP_MSGQ
=port:#Port<0.0>
Slot: 0
Connected: <0.4.0>
Links: <0.4.0>
Port controls linked-in driver: efile
=port:#Port<0.566>
Slot: 4528
Connected: <0.43.0>
Links: <0.43.0>
Port controls linked-in driver: efile
=port:#Port<0.584>
Slot: 4672
Connected: <0.45.0>
Links: <0.45.0>
Port is UNIX fd not opened by emulator: 2/2
=port:#Port<0.605>
Slot: 4840
Connected: <0.47.0>
Links: <0.47.0>
Port controls linked-in driver: tty_sl -c -e

```

Whoa! That's a lot of info.

I don't know how to read it or process it. For now. 

But, looking at it, is interesting.

### The break menu - An implementation of the Erlang emulator

The break menu and the behavior associated with it has nothing to do with Elixir and iex.

I mean, it has. But, in an indirect way.

Elixir is just using the Erlang Emulator.

It looks like when we run iex it loads the `Elixir` modules in to the [Erlang emulator](http://erlang.org/doc/man/erl.html).

This is great because it is not doing anything new.

Just use the existing systems in place.

Awesome.