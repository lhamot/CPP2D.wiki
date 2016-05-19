/!\ Page in construction

# Macro migration

## Understanding the pipeline of CPP2D

1. Preproccessing (Done by clang)
2. AST generation (Done by clang)
3. AST matchers applying
4. AST visitation and D priting

## Why this does'nt work?

Macro expantion is done by clang in the preproccessing phase.
Once it is done, there is no way to revert this process.
It produce working **D** code but with macro expanded. 
This is rarely what we want.

## Let's be done with easiest cases

```C++
// If your source code contain :
#define SIZE 36
// Replace by
static size_t const SIZE = 36;
```

```C++
// If your source code contain :
#define INT 	int
// Replace by
typedef int INT;
// or (C++11)
using INT = int;
```

```C++
// If your source code contain :
#define X(i)	((i) = (i) / 3)
// Replace by
template<typename T> T& X(T& i) { return i = i / 3; }
```

To be clear:

    __**Avoid to use macro when you can**__

## For more complexe cases, what do we want in the **D** code?

- Problem : **D** language has no macro.
- The nearest concept is mixin. ([https://dlang.org/mixin.html](https://dlang.org/mixin.html))
- We would like a convertion macro -> mixin.
- But mixed in text must form complete declarations, statements, or expressions. 
   - Then evenything is not convertible to **D** mixin.

## How to trick the macro expantion ?

## Optional argument to migrat macro

## What doesn't work yet?