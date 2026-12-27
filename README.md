A simple Compiler for c language .The compiler contains a parser , scanner,semantics and 3AC converter.

Run instruction:
    Run this commands in Linux terminal
    
        lex myScanner.l 
        
        yacc myParser.y -d 
        
        cc symbol.c lex.yy.c y.tab.c -o compiler -ll
        

## Example

Give the compiler a program on standard input:

    ./compiler < program.txt

It prints the symbol table and writes the three-address code to `output.txt`.

![A small C program and the three-address code generated for it](docs/images/example.png)
