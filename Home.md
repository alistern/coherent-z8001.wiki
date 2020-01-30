Welcome to the coherent-z8001 wiki!
## Tools
### GCC
Currently using this to test compile the reconstructed source. Doesn't handle pre-ansi C code very well so am doing the initial phase of the reconstruction with ANSI syntax. Also using GAS for the machine code files.
### DDT
Using DDT from CPM-8000 to disassemble the code. Unfortunately although designed to run on a Z8001 it is intended for non-segmented code. Hence lots of manual fix ups are required. Have hacked it about a bit to run on Linux and load the l.out coherent OS executable including the symbol table.
### Utilities
* symbol dump utility to output the symbol table to file.
* z8kdasm, another disassembler based on code from the P8000 project which borrows code from MAME. Added code to load l.out files with symbols. Had to fix a few bugs in the table. Added some value to symbol name substitution code but this needs more work to make it useful.
### Eclipse
It's context display is really helpful when trying to work out structure offsets.