# Now what does Fenrir look like?
Well, let me show you an example.
```fenrir
import std.stdio.#printLn

:main void do
    printLn "hello world"
end
```
This is the famous "Hello world" program in Fenrir. I know, I know, amazing. Instead of variables or functions, we unify them into symbols, whos names begin with a colon and then are followed by a type. You reference them elsewhere with just their name. Multiple symbols can have the same type, but it's resolved based on the return type or arguments of the function it's passed to or the function being called. 
