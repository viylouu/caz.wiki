Welcome to the caz wiki!

This is where all of the documentation of the caz language will be for now

# Getting Started
This sections dedicated to the fundamentals of the caz language

## Libraries
In caz, we provide you with a couple of libraries to use at your disposal, libraries are just collections of pre written code and vars essentially

Here's an example of importing the input/output library

```cas
#lib <std::io>
```

The # indicates that the library will be loaded in pre-compile time

This goes for any function that proceeds with a #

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


 

