# Smaller C

## What is Smaller C?

Smaller C is a simple and small single-pass C compiler.

Currently it generates 16-bit 80386+ assembly code for NASM,
which can then be assembled and linked into DOS .COM or .EXE programs.

The compiler is capable of compiling its own source code.

## What features are supported by Smaller C?

* _comments_, e.g. **/* comment */** and **// comment**
* decimal, octal and hexadecimal integer constants, e.g. **15**, **017**, **0xF**
* character constants, e.g. **'a'**, **'\''**, **'\n'**, **'\0'**, **'\x41'**
* string literals, e.g. **"string"** (with concatenation of adjacent string literals: **"str" "ing"** is equivalent to **"string"**; concatenation doesn't fully work when one of the adjacent strings is the result of expansion of a macro)
* **void**
* **char** (signed by default, can be changed to unsigned)
* **int**
* _functions_
* _arrays_ (including multidimensional) and _pointers_ of/to those
* _expressions_
* all "normal" _operators_ (except **?:** and **,** and except **.** and **->** because structures aren't currently supported)
* **sizeof** _expression_, **sizeof**( _type_ )
* global and local _declarations_ and _function prototypes_
* **extern**
* expression _initialization_ of _local_ variables (except arrays), e.g. **{ int len = strlen("az"); }**
* simple constant _initialization_ of _global_ variables (except arrays), e.g. **int two = 2, \*ptwo = &two; char* str = "string";** but not **int* pAfterTwo = &two + 1;**
* _declarations_ of variables _after statements_ (C99/C++-style), e.g. **{ int a = 1; printf("a=%d\n", a); int b = 2; printf("b=%d\n", b); }**
* _variadic_ functions with optional parameters represented as **...** similar to **printf()** (unfortunately, the **va_something** macros aren't currently supported)
* the _compound statement_, **{}**
* **if**, **else**
* **while**, **do**, **for** (C89-style, without variable declaration as in **for(int i=0;;)**), **break**, **continue**
* **switch**, **case**, **default** (simplified to only support what you usually see or write, no weird stuff)
* **return**
* **#define**, e.g. **#define TEN 10** (_parametrized_ macros like **#define DOUBLE(x) ((x)*2)** aren't currently supported)

## What features are NOT supported by Smaller C?

* most of the _preprocessor_
* constant _prefixes_ and _suffixes_ (e.g. **U**, **L**, **F**), e.g. **20L**, **30U**
* _wide_ characters and _wide_ string literals, e.g. **L'a'**, **L"string"**
* **enum**
* **long**, **signed**, **unsigned**
* **struct**, **union** and the accompanying operators **.** and **->**
* **const**, **volatile**, **static**
* **typedef**
* _incomplete types/arrays_, e.g. **extern int array[];** or **char s[] = "abc";**, the array dimensions must always be specified
* type _casts_, e.g. **int x = (int)&x;**
* _difference of two pointers_, e.g. **char* p = 0; p - p;**
* _array initialization_, e.g. **int arr[3] = {1, 2, 3};**, **char str[4] = "123";**
* _complex initialization of global pointers_, e.g. **int array[4]; int* p = &array[3];**, but **int* p = array;** is OK
* the _comma operator_, **,**
* the _conditional operator_, **?:**
* C99/C++-style **for** with variable declaration as in **for(int i=0;;)**
* **goto**
* _weird_ **switch()** statements
* declarations in the **switch** body as in **switch (expression) { case 5: int a; break; }**; it's OK to do have them inside embedded compound statements, e.g. **switch (expression) { case 5: { int a; } break; }**
* _variable-length arrays_ (AKA **VLAs**)
* K&R syntax
* _floating point_ arithmetic and **float**, **double**
* _complex-valued_ arithmetic and **_Complex**, **_Imaginary**
* **auto**, **inline**, **register**, **restrict**, **_Bool**
* probably, whatever I've forgotten to mention

## What limitations does Smaller C have?

* in the generated code, **CHAR_BIT** = 8, IOW, chars are 8-bit
* in the generated code, **sizeof(int)** = **sizeof(void*)** = **sizeof(void(*)())**, IOW, ints and pointers are same size, _far pointers_ are not supported
* 16-bit versions of the compiler may produce incorrect 32-bit assembly output because all constants will be evaluated and computed as 16-bit integers, truncated
* there are no redeclaration checks currently, e.g. **int i, i;** is considered valid, the first **i** is obscured by the second **i**
* there are no checks for duplicate **case** constants, e.g. **switch (a) { case 2: break; case 2: break; }**
* there are no checks for the missing **return** statement at the function end
* there are no type checks in the assignment operator **=** and in function parameter passing and values of types **char**, **int**, **void***, **_type_*** can be assigned to one another or passed as one another (this compensates the absence of type casts)

## How do I compile Smaller C?

(to be updated)

How to compile the compiler with Turbo C++ 1.01 in DOS/DosBox:
>  1. Just do it:
>     tcc.exe __cmplr.c

## How do I compile Smaller C with itself?

(to be updated)

>  1. Compile __cmplr.c with a C compiler of your choice (Turbo C/C++, Open Watcom C/C++, etc)
>     and get the executable, e.g. __cmplr_OpenWatcom.exe
>  2. Compile the compiler with itself, e.g.:
>     __cmplr_OpenWatcom.exe __cmplr.c >__cmplr.asm
>  3. Assemble the compiler's asm code with NASM:
>     nasm.exe -g -f obj __cmplr.asm
>  4. Use Turbo C++ 1.01 (effectively, its libraries and Turbo Linker) to make the .EXE:
>     tcc.exe __cmplr.obj
