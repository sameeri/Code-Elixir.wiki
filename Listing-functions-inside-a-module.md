Once, at an airport, an office asked me:

How many characters are there in your name?

I grinned.

I didn't know.

She made me count.

Just for fun.

There were 28.

And she exclaimed - 28? Wow!

I played around inside `iex` a bit this morning.

```sh
$> iex --werl
```

```sh
iex(1)> String.reverse "Thank You!"
"!uoY knahT"
```

Then, i wanted to find the characters in my name. 

```sh
iex(2)> String.length "Sameeri Pavan Kumar Marryboyina"
31
```

Okay that makes sense. I have three spaces inside my name.

### Functions inside the String module

I wanted to find what else i could do with Strings.

The docs say 

`Type out the module name, put a . and press [tab]`

And it [was not working for me early on](Windows---Aghhhh).

But inside `werl`, everything works.

```sh
iex(2)> String.
Break                   Casing                  Chars                   
Normalizer              Unicode                 at/2                    
capitalize/1            chunk/2                 codepoints/1            
contains?/2             downcase/1              duplicate/2             
ends_with?/2            equivalent?/2           first/1                 
graphemes/1             jaro_distance/2         last/1                  
length/1                ljust/2                 match?/2                
myers_difference/2      next_codepoint/1        next_grapheme/1         
next_grapheme_size/1    normalize/2             pad_leading/2           
pad_leading/3           pad_trailing/2          pad_trailing/3          
printable?/1            replace/3               replace/4               
replace_leading/3       replace_prefix/3        replace_suffix/3        
replace_trailing/3      reverse/1               rjust/2                 
slice/2                 slice/3                 split/1                 
split/2                 split/3                 split_at/2              
splitter/2              splitter/3              starts_with?/2          
to_atom/1               to_charlist/1           to_existing_atom/1      
to_float/1              to_integer/1            to_integer/2            
trim/1                  trim/2                  trim_leading/1          
trim_leading/2          trim_trailing/1         trim_trailing/2         
upcase/1                valid?/1                

```

Cool.

Now i can experiment.

```sh
iex(4)> String.upcase "downcase"
"DOWNCASE"

iex(5)> String.capitalize "sameeri pavan"
"Sameeri pavan"

```

We can, as we need try out the different functions. Yay!