Usage of various functions!

# .bash_nav
Functions that allow for better file system navigation.

### subl *
Goes to my install of Sublime Text 3. 

### desk *
Returns you to your desktop. 

### srcbash
Sources your .bashrc, contained in ~, and returns you to your previous working directory. 

# .bash_cpp
Functions that use clang to perform C++ compilation and linking, specifically written for Harvey Mudd College's CS70 class. 

### clangv [program filename] [optional: file extension of output]
Vanilla; fully compiles an independent C++ file.  
`clangv foo` will compile `foo.cpp` to `foo`  
`clangv foo z` will compile `foo.cpp` to `foo.z`  

### clangr [program filename] [optional: file extension of output]
Run; runs clangv on the file specified and immediately runs it for fast debugging. It is called exactly like clangv.  
`clangv foo` will compile `foo.cpp` to `foo`  
`clangv foo z` will compile `foo.cpp` to `foo.z`  

### clangp [program filename] [optional: file extension of output]
Partial; compiles a file to a -o file for linking later on. 
`clangp foo` will compile `foo.cpp` to `foo.o`
`clangp foo z` will compile `foo.cpp` to `foo.p`

### clangl [base program filename] [optional: other program to link in, any number]
Link; links an arbitrary number of source files into a base file.
`clangl foo bar baz` will link `bar.o` and `baz.o` into `foo.o`

### clangt

*These functions are currently customized to my file system. Substitute your own file path to make these work on your own computer.  