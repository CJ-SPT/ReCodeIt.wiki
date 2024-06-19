# Cross Compiler
![image](https://github.com/CJ-SPT/ReCodeIt/assets/161484149/98e45c95-5bb0-41ee-926b-5d4cf7761b55)

The cross compiler works in conjunction with the [manual re-mapper](https://github.com/CJ-SPT/ReCodeIt/wiki/Manual-Re%E2%80%90Mapper) to first, generate you a re-mapped reference, then cross compile your project back to the original reference. 

It does this by cloning your project to a local cache. Using [Roslyn](https://github.com/CJ-SPT/ReCodeIt/wiki/Manual-Re%E2%80%90Mapper), It then parses through the [abstract syntax tree](https://en.wikipedia.org/wiki/Abstract_syntax_tree) and finds matching tokens in your code that should be converted to types the original assembly can understand. It then changes those types, writes the source file back to disk and compiles your code. All in a single click of the `Compile Project` button.