/!\ Page in construction

# Understanding the pipeline of CPP2D

1. Preprocessing (Done by clang)
   - Included files insertion
   - Macro expansions
   - ```#if``` section removed or not
2. Parse and AST generation (Done by clang)
3. AST matchers applying
4. AST visitation and D printing

# Why this doesn't work?

Macro expansion is done by clang in the preprocessing phase.

Once it is done, there is no way to revert this process.

It produce working **D** code but with expanded macro. 

This is rarely what we want.

# Let's be done with easiest cases

```C++
// If your source code contains :
#define SIZE 36
// Replace by
static size_t const SIZE = 36;
```

```C++
// If your source code contains :
#define INT 	int
// Replace by
typedef int INT;
// or (C++11)
using INT = int;
```

```C++
// If your source code contains :
#define X(i)	((i) = (i) / 3)
// Replace by
template<typename T> T& X(T& i) { return i = i / 3; }
```

To be clear:

**_Avoid to use macro when you can_**

# Objective in the **D** code

- Problem : **D** language has no macro.
- The nearest concept is mixin. ([https://dlang.org/mixin.html](https://dlang.org/mixin.html))
- We would like a conversion macro -> mixin.
- But mixed in text must form _complete declarations, statements, or expressions_.
   - Then everything is not convertible to **D** mixin.

For example this kind of macro can't be migrated :
```C++
#define BEGIN {
#define END   }

BEGIN
  int x = 3;
  foo(x);
END
```

Because BEGIN and END are not a _complete declarations, statements, or expressions_.

# Workaround the macro expansion ?

## 1. ASTMatcher + custom printer

Let it expand, and use ASTMatcher to detect each expansions of a macro, and print it with a custom printer.
   - This method has not been used yet because it has many drawbacks.
      - Require specific code for each macro
      - Sometimes expanded code is not differentiable from other code
      - Require to add some custom printer for a specific project, which is not yet easy to do.

## 2. On-the-fly macro transformation

Transform the macro in order to:
- Produce a compilable **C++** code.
- Permit to detect the expansion when visiting the AST
- Convert the arguments
   - Some arguments can be expression, type, or just name

For the moment, this is the solution used.

### Problems
- Hack clang to change macro seams to not be straightforward.
- Introduce data in any expression/declarations, in the **C++** code, could break the compilation.
- Different kind of arguments need a different kind of migration
- The original arguments need to appear in the source code in order to be convertible.
- We can't add dummy informations in the code in the same way for expressions and for declarations.
- Need to produce a mixin version of the macro, and insert it in the **D** code

### Solutions
#### Hack clang Preprocessor

Overriding ```clang::PPCallbacks::MacroDefined``` and calling ```clang::PPCallbacks::EnterSourceFile``` on a fake (memory) source file it is possible to change the macro on the fly. This solution is tricky but I have no other.

#### Inserting data without breaking the compilation

##### Example for expressions :
```C++
#define CHECK(COND) check(COND, #COND, __LINE__)
// Become
#define CHECK(COND) \
  ("CPP2D_MACRO_EXPR", (("CHECK", cpp2d_dummy_variadic(COND)),  check(COND, #COND, __LINE__)))
```
- The comma operator will always return the right operand, then it is OK
- The flag **CPP2D_MACRO_EXPR** help to detect a macro expansion while visiting the AST
- After, we find the macro name (useful to print the **mixin** call in **D**)
- Then we find the call to **cpp2d_dummy_variadic**, helping to keep macro arguments and translate them.
   - An expression is printed as it is
   - A type is converted to expression : ```cpp2d_type<TYPE>()```
      - In this way we know it was a type when migrating to **D**
   - A name is converted to expression : ```cpp2d_name("NAME")```
      - In this way we know it was a name when migrating to **D**
- Finally we find the "normal" expansion of the macro, which is the value returned by the complete expression.

##### Example for statements/declarations :
```C++
#define UT_MACRO_STMT int a = 1; int b = 2;
// Become
#define UT_MACRO_STMT int CPP2D_MACRO_STMT = ("UT_MACRO_STMT", cpp2d_dummy_variadic());\
 int a = 1; int b = 2;\
int CPP2D_MACRO_STMT_END;
```
- The variables **CPP2D_MACRO_STMT** and **CPP2D_MACRO_STMT_END** help to detect a macro expantion while visiting the AST
- After, we find the macro name and **cpp2d_dummy_variadic**, working like for the expressions.
- Finally we find the "normal" expansion of the macro, which is the value by the complete expression.

# Optional argument to migrate macro

When calling **cpp2d**, two options are dedicated to macro :

## expression
```-macro-expr``` is used in order to migrate macro which are expended as expression.
For example:
```C++
#define UT_MACRO_EXPR(A, B) (A + B)
```
The **UT_MACRO_EXPR** macro is like a function call, so it is callable like an expression.

## statements/declaration

If the macro is a complete statement (finishing with a semicolon), or a declaration, use the ```-macro-stmt``` option.
For example:
```C++
#define UT_MACRO_STMT  \
int a = 1; \
int b = 2;
```
This code can't be used like an expression. You need ```-macro-stmt```.

## Arguments

Options ```-macro-expr``` and ```-macro-stmt``` both need some arguments to work.
The bacis is to call with the macro name : ```-macro-stmt=UT_MACRO_STMT```
But you also need to specify the type of each arguments, after a slash:
 - **n** : The argument is considered as a name. It will stay unchanged.
 - **t** : The argument is considered as a type. It will be migrated.
 - **e** : The argument is considered as an expression. It will be migrated.

Some examples :
```-macro-expr=UT_MACRO_EXPR/nn -macro-stmt=UT_MACRO_STMT```

The slash is not necessary if there is no arguments.

# What does work yet and what doesn't?

- macro which doesn't expand as an expression nether a statement don't work.
   - Workarounds are :
      - Change the macro in your source code
      - Just let it expand
      - Let it expand and write a custom matcher and a custom printer
         - For now it is done in ```MatchContainer::getMatcher```, but it will probably change.
- The code of the macro is converted as it is to a **D** mixin, but is not translated to **D** language. You have to translate it yourself.
- As a consequence, macro call inside macro will not be changer to mixin call.