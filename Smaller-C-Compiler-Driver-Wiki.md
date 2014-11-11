# Smaller C Compiler Driver (Draft)
&nbsp;

[What is Smaller C Compiler Driver?](#wiki-what-is-smaller-c-compiler-driver)

[What features does Smaller C Compiler Driver support?](#wiki-what-features-does-smaller-c-compiler-driver-support)

[How do I compile Smaller C Compiler Driver?](#wiki-how-do-i-compile-smaller-c-compiler-driver)

[How do I run Smaller C Compiler Driver?](#wiki-how-do-i-run-smaller-c-compiler-driver)

[Limitations and implementation details](#wiki-limitations-and-implementation-details)

## What is Smaller C Compiler Driver?

Smaller C Compiler Driver (henceforth, driver) is a utility that simplifies the use of the Smaller C Core Compiler. It invokes the core compiler (smlrc), the assembler (nasm) and the linker (smlrl) as necessary and with appropriate parameters, making it easier to do common compilation tasks. It is expected to be the primary user interface for the compiler as a whole.

## What features does Smaller C Compiler Driver support?

The driver functions similarly to gcc, letting the user:
* Compile, or, more appropriately, translate C files into assembly files for further compilation into object files or for inspection and troubleshooting
* Compile C and assembly files into object (x86 ELF) files, optionally storing the object files into a standard archive file that can then be used as a library
* Link object and archive files into DOS, Windows, Linux and flat executables
* Compile and link C, assembly, object and archive files into executables, all in one command
* Specify compilation options and define macros at compile time (as opposed to defining the macros in the source code)

## How do I compile Smaller C Compiler Driver?

Use your favorite C compiler (or Smaller C itself). You will need to define one of the following macros at compile time to compile for the host platform of the choice: HOST_DOS, HOST_WINDOWS, HOST_LINUX. The host platform is the platform, where you intend to run the driver and the entire Smaller C. For example, you could do it like this:

> gcc -Wall -Wextra -O2 -DHOST_LINUX smlrcc.c -o smlrcc

or

> smlrcc -Wall -dosh -DHOST_DOS smlrcc.c -o smlrcc.exe

Irrespective of the host platform, the driver and the rest of Smaller C are able to target (that is, compile and link for) all other platforms.

## How do I run Smaller C Compiler Driver?

Typically, you run it like this:

> smlrcc [option(s)] \<input file(s)\>

If there are many input files, you can create a special text file listing all those input files and instead provide that file's name prefixed with the at (@) character. This is especially useful when compiling in DOS, where command lines are restricted to some 120+ characters, and when creating an archive file (library) out of many files. You can store the options in this file as well. The options and the file names must be separated by white space (spaces, tabs or new line characters, whichever you choose). Note: currently, spaces in file names aren't supported inside @-files.

Some basic examples follow.

Compile several source files (and link together with the standard library) into a DOS executable:

> smlrcc -dosh file1.c file2.asm -o file12.exe

Compile one or more source files into object files:

> smlrcc -dosh -c file1.c -o file1.o

> smlrcc -dosh -c file1.c file2.asm

Link several object files (together with the standard library) into a Windows executable:

> smlrcc -win file3.o file4.o -o file34.exe

Compile several source files into a DOS library (note the -c option and the .a extension):

> smlrcc -dosh -c file5.c file6.c file7.asm -o lib567.a

Compile one or more C files into assembly files (note the -S option):

> smlrcc -linux -c -S file8.c -o file8.asm

> smlrcc -linux -c -S file8.c file9.c

Options:
* -o \<output assembly/object/archive/executable file\>
* -stack \<number\>
* -map \<somefile.map\>
* -entry \<name\>
* -origin \<number\>
* -v or -verbose
* -signed-char
* -unsigned-char
* -leading-underscore
* -no-leading-underscore
* -winstack
* -Wall
* -tiny
* -dost
* -small
* -doss
* -huge
* -dosh
* -pe
* -win
* -elf
* -linux
* -flat16
* -flat32
* -c
* -S
* -I\<path\>
* -SI\<path\>
* -D\<macro[=definition]\>
* -SL\<path\>

## Limitations and implementation details

* file names of default output asm/obj files
* default exe names
* spaces in file names
* search for system header and library files
* #include "header.h": file searched in current directory
