This page is dedicated to the entirety* of the caz language!

# Preprocessors
This section contains all of the preprocessors available in caz  

## Libraries
In caz, we provide you with a couple of libraries to use at your disposal

Here's an example of importing the input/output library

```caz
#lib <std::io>
```

The **#** indicates that this "function" will be "called" at compile time  
> This is also known as a "Preprocessor"  
> This goes for anything that is prefixed with **#**

With the io library, we can use certain functions from that library as such
```caz
#lib <std::io>

io::println()
```
If wanted, you can set the io library to be available to use within the file scope without typing "io::"

Doing so looks like this
```caz
#lib <std::io>

#use io

println()
```  

If you dont want to do that (or cant) you can instead alias the package  
which means you type *x* instead of *y*  
```caz
#lib <std::io> as hello

hello::println("hello world!")
```
Internally, this replaces all instances of `hello` with `std::io` at compile time

## Imports
In caz, you can also do something similar to libraries, just with your own code!  

Since libraries are only for language defined things, you cant use your code in that preproc  
However, you *can* import your own code, just with a different preproc  
Heres an example:
```caz
#imp <dir::file>
```
This will load the file at the path relative to the project directory (or where you run the build command).

So lets say you have this structure
```
├── main.caz
└── foo
    └── bar.caz
```
"How can we access the contents of `bar.caz` in `main.caz`?" you might be asking  
It's simple!
```caz
#imp <foo::bar>

bar::fizz_buzz()
```
This will call the function "fizz_buzz" from `bar.caz`

You can also alias this!  
```caz
#imp <foo::bar> as hello

hello::fizz_buzz()
```

You can also use `#use` with `#imp`  
This goes for all package preprocs  
```caz
#imp <foo::bar>

#use bar

fizz_buzz()
```

## Package Structure
In caz, the package structure (the thing in import/libraries) is a little... odd  
Overall, heres how it looks:  
```caz
#imp <std::io>
```
Imports the package at the location relative to the language directory  
`std` is a folder, `io` is a file (.caz)  

You can import all of std aswell  
```caz
#imp <std::*>
```
The star means all  

You can also import all of the language packages, though this is not recommended  
```caz
#imp <*>
```

```caz
#lib <foo::bar>
```
Imports the package at the location relative to the project directory, or where you run the build command  
Same stuff goes for #lib as #imp  

These preprocessors are known as "package preprocs"  
All the package preprocs have the same structure in treesitter  
```javascript
preproc_pkg: $ => seq(
  choice($.package_imp, $.package_lib), // #imp or #lib
  '<',
  $.resolve, // package
  '>',
  optional(seq(
    'as',
    $.ident // identifier
  ))
)
```

where resolve is  
```javascript
resolve: $ => prec.right(seq(
  $.ident,
  repeat(seq('::', $.ident)),
  optional($.resolve_all)
)),

resolve_all: $ => seq('::', '*')
```

## Externals
Externals are functions defined by packages not in the current directory  
These can be dynamic/static libraries, or just utilities provided by the os  
You can get them by using the `#extern` preproc  
Heres a snipped provided by std::io
```caz
#extern puts :~ (val: str) >> i32
println :~ (val: str) { puts(val) }
```
This takes the `puts` utility and uses it to print to the console!  

Heres a snippet from the treesitter for #extern
```javascript
preproc_extern: $ => seq(
  '#extern',
  $.ident, // identifier
  $.const_decl, // ":~" or ": type ~"
  $.decl_param_list, // function parameter list
  optional(seq(
    '>>',
    $._type
  )),
)
```

## Loading Files
You can bake file data into an application by using the `#load` preproc  
This is similar to how odin does it, just not exactly  
```caz
data := #load("path relative to project root", output_type)
```
At compile time, every instance of `#load` gets replaced by the file data.  

Heres a snippet from the treesitter  
```javascript
preproc_load: $ => seq(
  '#load',
  $.param_list // "( parameters )"
)
```

## Defers
Defers are basically just the way odin does it, just as a preprocessor  
At compile time, it copies all of the statements to the end of every possible program quit (assert, return, etc.)  
```caz
#defer io::println("bye world")
#defer io::println("i am not* a robot")
io::println("hello world")
```
outputs:
```
hello world
i am not* a robot
bye world
```
  
Currently, there has been no treesitter definition for defers so far