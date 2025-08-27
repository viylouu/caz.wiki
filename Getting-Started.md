This section is dedicated to the fundamentals of the caz language

## Libraries
In caz, we provide you with a couple of libraries to use at your disposal

Here's an example of importing the input/output library

```cas
#lib <std::io>
```

The **#** indicates that this "function" will be called before the program is compiled
This goes for anythng that is prefixed with **#**

With the io library, we can use certain functions from that library as such
```cas
#lib <std::io>

io::println()
```
If wanted, you can set the io library to be avalible to use within the file scope without typing "io::"

Doing so looks like this
```cas
#lib <std::io>

#use io

println()
```

## Imports
In caz, you can also do something similar to libraries, just with your own code!  

Since libraries are only for language defined things, you cant use your code in that func  
However, you *can* import your own code, just with a different func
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