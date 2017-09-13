Usage of various functions!

# .bash_nav
Functions that allow for better file system navigation.

### subl *
Goes to my install of Sublime Text 3. 

### desk *
Returns you to your desktop. 

### srcbash
Sources your .bashrc. 

# .bash_cpp
Functions that use clang to perform C++ compilation and linking, specifically written for Harvey Mudd College's CS70 class. 

### clangv [program filename] [optional: file extension of output]
Vanilla; fully compiles an independent C++ file.  
`clangv foo` will compile `foo.cpp` to `foo`  
`clangv foo z` will compile `foo.cpp` to `foo.z`  

### clangr [program filename] [optional: file extension of output]
Run; runs clangv on the file specified and immediately runs it for fast debugging. It is called exactly like clangv.  
`clangr foo` will compile `foo.cpp` to `foo` and run `./foo`  
`clangr foo z` will compile `foo.cpp` to `foo.z` and run `./foo.z`  

### clangp [program filename] [optional: file extension of output]
Partial; compiles a file to a -o file for linking later on.  
`clangp foo` will compile `foo.cpp` to `foo.o`  
`clangp foo z` will compile `foo.cpp` to `foo.p`

### clangl [base output file name] [output file to link in] [optional: other output files to link in, any number]
Link; links an arbitrary number of source files into a base file, then runs the compiled final product automatically. The .o output files must already exist.  
`clangl foo bar baz` will link `bar.o` and `baz.o` into `foo.o` and run the resulting `./foo`

### clangt [base output file name] [output file to link in] [optional: other output files to link in, any number]
Total; compiles all given files into .o output files and links all of these output files (except the first one) into the first file given. Then it runs the result.   
`clangt foo bar baz` will compile these files into `foo.o`, `bar.o`, and `baz.o`, then link `bar.o` and `baz.o` into `foo.o` and run the resulting `./foo`  

### clangd [base output file name] [output file to link in] [optional: other output files to link in, any number] 
Delete; duplicates clangt functionality and then deletes all .o output files and executable files.  
`clangt foo bar baz` will compile these files into `foo.o`, `bar.o`, and `baz.o`, then link `bar.o` and `baz.o` into `foo.o`, run the resulting `./foo`, and finish by deleting `foo.o`, `bar.o`, `baz.o`, and `foo`

*These functions are currently customized to my file system. Substitute your own file path to make these work on your own computer.  