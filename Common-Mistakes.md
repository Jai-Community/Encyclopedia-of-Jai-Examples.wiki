## Incorrect Variable Declaration
**Problem:** Placing the variable type declaration before the variable identifier
```jai
// ❌ WRONG - Placing the variable type declaration before the variable identifier
int x;
```

**Solution:** Place the variable identifier before the type declaration
```jai
// ✅ CORRECT - Place the variable identifier before the type declaration
x: int;
```

## Type Mismatch
**Problem:** Assigning the wrong type for a variable.
```jai
// ❌ WRONG - assign a value that does not match the variable type.
x: int = "Pacman";
```

**Solution:** Match the type of the variable with a valid variable value.
```jai
// ✅ CORRECT - Assign a variable with a valid value.
x: int = 10;
```


## Misspelling a Variable 
**Problem:** Misspelling an identifier.
```jai
function :: () {
    number := 100;
    // ❌ WRONG - spelling 'nomber' wrong
    nomber += 100;
}
```

**Solution:** Carefully check each identifier.
```jai
function :: () {
    number := 100;
    // ✅ CORRECT - Carefully check each identifier.
    number += 100;
}
```

## Forgetting the Semicolon
**Problem:** Forgetting to end a programming statement with a semicolon.
```jai
// ❌ WRONG - programming statement is missing a semicolon
z := x + y   // missing semicolon ';'
```

**Solution:** Ending a programming statement with a semicolon.
```jai
// ✅ CORRECT - end a programming statement with a semicolon.
z := x + y;
```

## Incorrect Variable Type Inference
**Problem:** Using the 'auto' keyword to do C++ type inference.
```jai
// ❌ WRONG - using C++ 'auto' keyword. this is not correct Jai syntax
auto x = 10;
```

**Solution:** use the `:=` operator for Jai type inference
```jai
// ✅ CORRECT - uses 'x := 10' and infers the type.
x := 10;
```

## Incorrect Casting Syntax
**Problem:** Using incorrect cpp casting syntax in Jai
```cpp
// ❌ WRONG - using cpp casting syntax
float f = (float)some_int;
float f2 = static_cast<float>(some_int);
```
**Solution:** cast using `cast(float) some_int` or `xx some_int` for autocast.
```jai
// ✅ CORRECT - using correct jai casting syntax
f := cast(float) some_int;
f2 := xx some_int;  // autocast — when you don't care about the exact type
```

## Not Casting Function Parameters
**Problem:** In Jai, one must cast the function parameters to the correct type when passing values to a function
```jai
function :: (a: u8) {
    // function body...
}

a: int = 127;
// ❌ WRONG - pass variable 'a' into a function without doing any casting
function(a);
```

**Solution:** Cast the values to the correct types when passing the values to a function.
```jai
function :: (a: u8) {
    // function body...
}

a: int = 127;
// ✅ CORRECT - cast variable 'a' to a 'u8' type. then call 'function' 
function(cast(u8) a);
```

## Writing switch instead of using if-case
**Problem:** Jai has no `switch` keyword. The equivalent is `if variable == {` followed by `case` statements. Beginners instinctively reach for `switch`:
```cpp
// ❌ WRONG - switch does not exist
switch x {
    case 0: print("zero\n");
    case 1: print("one\n");
}
```
**Solution:** Use `if variable == {` followed by `case` statements. Note also that each `case` ends with a semicolon, not a colon.
```jai
// ✅ CORRECT - use the correct Jai if-case statement
if x == {
case 0;  print("zero\n");
case 1;  print("one\n");
case;    print("other\n");  // default
}
```

## Putting break inside if-case expecting it to exit the case
**Problem:** In C-style languages, `break` exits a `switch` case. In Jai, `break` inside an `if-case` tries to `break` out of an enclosing loop, not the `case` block. Cases in Jai don't fall through by default, so no `break` is needed at all.

```jai
for 0..5 {
    if it == {
    case 2;
        print("two\n");
        break;  // ❌ WRONG - this breaks the for loop, not the case!
    case 3;
        print("three\n");
    }
}
```
**Solution:** Do not write break inside a case. Cases in Jai don't fall through by default, so no `break` is needed at all. If you actually want C-style fallthrough, use `#through;` explicitly.
```jai
// ✅ CORRECT - don't write break inside a case
for 0..5 {
    if it == {
    case 2;  print("two\n");
    case 3;  print("three\n");
    }
}
```

## Writing else if as two words in an if-case
**Problem:** There's no `else if` analog inside `if-case` blocks. Adding extra `else if` blocks after you've opened an `if x == {` is wrong — just keep writing `case` statements.
```jai
// ❌ WRONG - mixing if-else with if-case
if x == {
case 0;
    print("zero\n");
else if x == 1     // syntax error
    print("one\n");
}
```
**Solution:** `else if` is only valid in a regular `if/else` `if/else` chain, not inside a `if x == {}` block.
```
// ✅ CORRECT - just add more cases
if x == {
case 0;  print("zero\n");
case 1;  print("one\n");
}
```

## Forgetting the == in an if-case block
**Problem:** The `if-case` syntax requires `if variable ==  {` — the `==` is not optional. Forgetting it produces either a compile error or unexpected behavior.
```jai
// ❌ WRONG - missing '==' operator after the 'if-case'
if x {
case 0;  print("zero\n");
}
```
**Solution:** Put the `==` after the variable.
```
// ✅ CORRECT - Put the `==` after the variable.
if x == {
case 0;  print("zero\n");
}
```

## No new keyword — it's a regular function New
**Problem:** In C++, `new` is a built-in keyword. In Jai, `New` is just a regular function call. The allocator is controlled through the context, not by overloading `operator new`:
```cpp
// ❌ WRONG - there is no 'new' keyword in Jai
Object* obj = new Object();
delete obj;
```
**Solution:** Call the `New` Jai function to dynamically allocate memory.
```jai
// ✅ CORRECT - call the 'New' function in Jai.
obj := New(Object);
free(obj);
```

## Incorrect Ternary Operator
**Problem:** Using the incorrect C++ ternary operator syntax.
```cpp
// ❌ WRONG - C++ style ternary operator
int x = 1 < 2? 1 : 2;
```

**Solution:** Use the `ifx` keyword to perform Jai ternary operator syntax.
```jai
// ✅ CORRECT - use 'ifx' for a ternary operation
x: int = ifx 1 < 2 then 1 else 2;
```

## No constructors fire on struct declaration
**Problem:** Assuming C++ constructor initialization in Jai. But Jai does not have constructors in the language.
```cpp
// ❌ WRONG - must call constructor before using the struct
Object obj;
```
**Solution:** Create an initialization function to initialize the object. Explicitly handle initialization.
```jai
// ✅ CORRECT - call 'init' for the object.
obj: Object;
init(*obj); // call initialization explicitly
```

## Function Pointer Type Mixup
**Problem:** The `(int)` type can be mistaken for a integer type. `(int)` is not an integer, but rather a function pointer type to a function which takes one integer parameter.
```jai
// ❌ WRONG - this is a function pointer, not an integer.
a: (int) = (1); 
```
**Solution:** Assign the function pointer to an appropriate function signature. Assign variables such that they do not run into type mismatches.
```jai
// ✅ CORRECT
function :: (a: int) {

}

a: (int) = function;
```

## No Tuple Type
**Problem:** Jai does not use tuple types. Function pointer types can get accidentally mistaken as tuple types.
```jai
// ❌ WRONG - this is a function pointer, not a 'tuple'.
a: (int, int) = (1, 2); 
```
**Solution:** Assign the function pointer to an appropriate function signature. Assign variables such that they do not run into type mismatches.
```jai
// ✅ CORRECT
function :: (a: int, b: int) {

}

a: (int, int) = function;
```

## No const keyword
**Problem:** Jai has no `const`. Constants use `::` at declaration time. There's no way to mark a function parameter as `const`:
```cpp
// ❌ WRONG - cannot make function parameters 'const'
void foo(const int x) { ... }
```

**Solution:** Pass parameters into functions as normal. Do not worry about constants.
```jai
// ✅ CORRECT - call the function using Jai syntax.
foo :: (x: int) { ... }
```

## Confusing := and :: for procedures and constants

**Problem:** Beginners sometimes try to define a function with `:=` instead of `::`, which doesn't declare a constant procedure - it declares a variable holding a function value, which is a different thing.
```jai
// ❌ WRONG - This defines a constant procedure (correct and typical):
func := () {
    print("hello\n");
}
```

**Solution:** Define a function declaration using `::`.
```jai
// ✅ CORRECT - This declares a variable of function-pointer type (probably not what you wanted):
func :: () {
    print("hello\n");
}
```

## Accessing enum members without the type prefix
**Problem:** Enum values must be prefixed with the enum type name (or accessed via `.` shorthand when the type is already known from context). Bare names won't resolve:
```
Direction :: enum { NORTH; SOUTH; EAST; WEST; }

// ❌ WRONG - bare name
d := NORTH;
```
**Solution:** Access the Enum Value with the enum type name or the `.` shorthand when the type is known.
```
Direction :: enum { NORTH; SOUTH; EAST; WEST; }
// ✅ CORRECT - full qualification
d := Direction.NORTH;

// ✅ CORRECT - shorthand dot when the type is known from context
d: Direction = .NORTH;
```


## Misunderstanding defer inside loops
`defer` in Jai executes at the end of the current scope, not the end of the function. Inside a loop body, a deferred statement runs at the end of each loop iteration, not when the function returns. This differs from what some people expect coming from Go as well.

```jai
for 0..2 {
    defer print("deferred\n");
    print("loop body\n");
}

// Output:
// loop body
// deferred
// loop body
// deferred
// loop body
// deferred
```

## Print Mistakes
**Problem:** Jai's print doesn't use C-style format specifiers. % is a universal placeholder:
```cpp
// ❌ WRONG - '%d' and '%f' are C-style format specifiers. not needed in Jai.
printf("Value: %d, float: %f\n", x, y);
```

**Solution:** Use only '%' to format the print function correctly.
```jai
// ✅ CORRECT - Format functions using '%'
print("Value: %, float: %\n", x, y);
```

## No header files, no #include
**Problem:** There is no preprocessing step (e.g. `#include`) and no header/implementation split. Use `#import` for modules and `#load` for other `.jai` files.
```cpp
// ❌ WRONG - no #include directive.
#include <stdio.h>
```
**Solution:**  Use `#import` for modules and `#load` for other `.jai` files.
```jai
#import "Basic";    // standard library module
#load "my_utils.jai";
```

## Incorrect := Assign Usage
**Problem:** Using `:=` everywhere out of habit, accidentally creating a new variable in the current scope instead of assigning to an existing one.
```jai
x := 10;
if true {
    // ❌ WRONG - this creates a NEW x, shadows the outer x
    // the outer x is still 10 after this block
    x := 99;
}
```
**Solution:** Use `=` to assign to a currently existing variable instead of accidentally shadowing a current variable.
```jai
x := 10;
if true {
    // ✅ CORRECT - Format functions using the correct Jai syntax
    x = 99;   // assigns to the existing x
}
```

## Forgetting that Jai strings are not null-terminated
**Problem:** If you're interfacing with any C library or doing byte-level string work, remember that Jai strings carry a `count` and a `data` pointer — there is no null byte at the end. Passing a raw Jai string's .data pointer to a C function expecting a null-terminated string is a bug.
```jai
// ❌ WRONG - s.data is NOT null-terminated — do not pass raw to C APIs such as c_style_strlen
s := "hello";
c_style_strlen(s.data); // call a function that uses null-terminated strings. 
```
**Solution:** use `to_c_string` to translate strings into null-terminated strings.
```jai
// ✅ CORRECT - use a helper like to_c_string() from the Basic module instead
s := "hello";
c_style_strlen(to_c_string(s)); // call a function that uses null-terminated strings. 
```

## Leaving variables uninitialised with ---
**Problem:** Jai gives you the ability to explicitly mark a variable as uninitialized for performance reasons with `= ---`. Beginners sometimes use this thinking it's just a style thing, not realizing it means the variable genuinely has undefined behavior until written to - reading it before writing is a bug.
```jai
// ❌ WRONG - explicitly uninitialized — undefined behavior if read before assignment
x: int = ---;
print("%\n", x); // dangerous!
```
**Solution:** use the default integer value of 0.
```jai
// ✅ CORRECT - If you just want zero, use the default:
x: int; // safely zero-initialized
```

## Incorrect Function Declaration
**Problem:** Using the wrong C-like functions syntax in Jai
```C
// ❌ WRONG - This is the incorrect function format. This is not C.
int function(int a, int b) {

}
```

**Solution:** Format functions using the correct Jai syntax, placing identifiers before types.
```jai
// ✅ CORRECT - Format functions using the correct Jai syntax
function :: (a: int, b: int) -> int {

}
```

## Incorrect Range For Loop
**Problem:** For Loop Range is [x, y] inclusive. A For Loop `for i : 0..10` will loop `i=10`. If one tries to do `for i : 0..arr.count`, it will trigger an array index out of bounds error.
```jai
// ❌ WRONG - for loop range is [x, y] inclusive. 
// this loop will execute arr[10], which will be wrong.
arr: [10] int;
for i : 0..arr.count {
    print("%\n", arr[i]);
}
```

**Solution:** Do `for i : 0..arr.count-1` to take into account of the [x, y] inclusive for loop.
```jai
// ✅ CORRECT - for loop range is [x, y] inclusive. 
// this loop will end at arr[9], which is the end of the loop.
arr: [10] int;
for i : 0..arr.count-1 {
    print("%\n", arr[i]);
}
```

## Iterating by value and expecting to modify the array
**Problem:** When you `for` over an array normally, `it` is a copy of the element. Modifications to `it` don't affect the original array. To modify elements in place, iterate by pointer using `for *`:
```jai
array := int.[1, 2, 3, 4, 5];
// ❌ WRONG - modifies a copy, array is unchanged
for array {
    it *= 2;
}
```

**Solution:** Iterate by pointer using `for *` to modify elements in place.
```jai
// ✅ CORRECT - iterate by pointer
for * array {
    it.* *= 2;
}
```

## Not using array_reserve before large batch additions to dynamic arrays
**Problem:** Beginners will add items to a dynamic array one at a time in a loop without reserving space first. This causes repeated reallocations as the array grows. If you know the count upfront, reserving is far more efficient.
```jai
// ❌ WRONG - Inefficient: many allocations as the array grows
arr: [..] int;
for 0..999  array_add(*arr, it);
```

**Solution:** If you know the count upfront, reserving is far more efficient.
```jai
// ✅ CORRECT - one allocation up front
arr: [..] int;
array_reserve(*arr, 1000);
for 0..999  array_add(*arr, it);
```

## Wrong Pointer Address Of Operation
**Problem:** Using the C++ address of operator instead of the Jai address of operator.
```cpp
// ❌ WRONG - This is C++ style declaration '&' operator. Need to use proper Jai syntax.
int a = 5;
int* b = &a;
```

**Solution:** Use the appropriate Jai address of operator.
```jai
// ✅ CORRECT - using the '*' for getting the address.
a : int = 5;
b : *int = *a;   // * takes the address
```

## Wrong Pointer Dereference Operation
**Problem:** Using the C++ dereference operator instead of the Jai dereference operator.
```cpp
// ❌ WRONG - This is C++ style declaration '*' operator. Need to use proper Jai syntax.
int *b;
int val = *b;
```

**Solution:** Use the appropriate Jai address of operator.
```jai
// ✅ CORRECT - using the '*' for getting the address.
b: *int;
val := b.*;   // also correct
```

## Using commas instead of semicolons in struct bodies
**Problem:** Struct members are separated by semicolons, not commas. This trips people up because many languages (and even Jai's own struct initializers) use commas.
```jai
// ❌ WRONG - commas between struct members
Vec3 :: struct {
    x: float,
    y: float,
    z: float
}
```

**Solution:** Separate struct members by semicolons instead of commas.
```jai
// ✅ CORRECT - semicolons between struct members
Vec3 :: struct {
    x: float;
    y: float;
    z: float;
}
```

## No -> for pointer member access
**Problem:** C++ uses `->` to access struct members through a pointer. Jai just uses `.` everywhere:
```cpp
// ❌ WRONG - This is C++ style struct member pointer '->' operator. Need to use proper Jai syntax
person->name = "Alice";
```
**Solution:** Use Jai struct member `.` access operator.
```jai
// ✅ CORRECT - using the '.' for getting the address.
person.name = "Alice";  // works whether person is a value or a pointer
```

## Forgetting to pass dynamic arrays by pointer
**Problem:** Dynamic arrays must be passed by pointer `(*[..] T)` if you want to modify them inside a function. If you pass them by value, you're working on a copy and `array_add` calls won't affect the original:
```jai
// ❌ WRONG - adds to a copy, original is unchanged
function :: (arr: [..] int) {
    array_add(*arr, 42);
}
```

**Solution:** Pass the dynamic array by pointer to modify the array inside a function.
```jai
// ✅ CORRECT - pass array to function by pointer
function :: (arr: *[..] int) {
    array_add(arr, 42);
}
```

## No Member Functions
**Problem:** In Jai, functions do not "belong" to particular objects.
```jai
Object :: struct {
    x: int;
    // ❌ WRONG - this is a regular function, not a member function. there is no concept of this/self
    set_x :: (x: int) {
        self.x = x;
    }
}
```

**Solution:** Add a parameter that points to the struct that you want to modify. Use a regular function.
```jai
Object :: struct {
    x: int;
}

// ✅ CORRECT - regular function
set_x :: (self: *Object, x: int) {
    self.x = x;
}
```

## Unsigned Signed Type Mismatch

**Problem:** Jai is stricter than C and does not allow implicit unsigned to signed type conversion.

```jai
// ❌ WRONG - Confusing comparison
a: s32 = -1;
b: u32 = 1;
if a < b {
    print("This might not print when you expect!\n");
}
```

**Solution:** Be explicit about conversions and comparisons.

```jai
// ✅ CORRECT - Explicit handling
a: s32 = -1;
b: u32 = 1;
if a < 0 || cast(u32) a < b {
    print("Clear intent\n");
}

// Or make sure the types match
a: s32 = -1;
b: s32 = 1;
if a < b {
    print("Clear intent\n");
}

```
## Dangling Pointers After Scope
**Problem:** Returning pointers to stack-allocated memory.

```jai
// ❌ WRONG - Dangling pointer!
create_vector :: () -> *Vector3 {
    v: Vector3;
    v.x = 1.0;
    v.y = 2.0;
    v.z = 3.0;
    return *v;  // DANGER! v goes out of scope
}
```

**Solution:** Allocate on heap or return by value.

```jai
// ✅ CORRECT - Return by value
create_vector :: () -> Vector3 {
    v: Vector3;
    v.x = 1.0;
    v.y = 2.0;
    v.z = 3.0;
    return v;  // Safe, copies the value
}

// Or allocate on heap
create_vector_heap :: () -> *Vector3 {
    v := New(Vector3);  // Heap allocation
    v.x = 1.0;
    v.y = 2.0;
    v.z = 3.0;
    return v;  // Safe, but caller must free
}
```

## Implicit Type Conversions

**Problem:** Check the numerical bounds of the integer before casting. Be aware of the ranges of the integers.

```jai
// ❌ WRONG - s64 is bigger than s32
x: s64 = 1000000000000;
y: s32 = x;
print("y = %\n", y);
```

**Solution:** Use explicit casts and be aware of ranges.
```jai
// ✅ CORRECT - Explicit cast with awareness
x: s64 = 1000000000000;
y: s32 = cast(s32) x;  // Still truncates, but explicit
// Better: Check range first
if x >= S32_MIN && x <= S32_MAX {
    y: s32 = cast(s32) x;
} else {
    // Handle error
}
```

## No ++ or -- operators
**Problem:** Attempting to use ++/-- operators. But Jai does not have such operators.
```cpp
// ❌ WRONG - ++/-- are not in the language.
i++;
i--;
```
**Solution:** Jai has no increment/decrement operators. Use += 1:
```jai
// ✅ CORRECT - use += 1 and -= 1 instead.
i += 1;
i -= 1;
```

## Double Free

**Problem:** Freeing the same memory twice.

```jai
// ❌ WRONG - Double free
data := alloc(size_of(MyStruct));
// ... use data ...
free(data);
// ... later ...
free(data);  // CRASH! Already freed
```

**Solution:** Free the memory only once.

```jai
// ✅ CORRECT
data := alloc(size_of(MyStruct));
// ... use data ...
free(data);
```

## Forgetting to Free Dynamic Arrays

**Problem:** Dynamic arrays need explicit cleanup.

```jai
// ❌ WRONG - Memory leak
process_data :: () {
    items: [..] int;
    array_add(*items, 1);
    array_add(*items, 2);
    array_add(*items, 3);
    // Function ends - memory leaked!
}
```

**Solution:** Always free dynamic arrays or use defer.

```jai
// ✅ CORRECT
process_data :: () {
    items: [..] int;
    defer array_free(items);  // Cleanup guaranteed
    
    array_add(*items, 1);
    array_add(*items, 2);
    array_add(*items, 3);
}
```

## String Concatenation in Loops

**Problem:** Repeatedly reallocating strings.

```jai
// ❌ WRONG - Quadratic complexity
build_message :: (items: [] string) -> string {
    result := "";
    for item: items {
        result = sprint("%% ", result, item);  // Reallocates every time!
    }
    return result;
}
```

**Solution:** Use String_Builder.

```jai
// ✅ CORRECT - Linear complexity
build_message :: (items: [] string) -> string {
    builder: String_Builder;
    defer free_buffers(*builder);
    
    for item: items {
        append(*builder, item);
        append(*builder, " ");
    }
    
    return builder_to_string(*builder);
}
```

## Premature Bounds Checking Removal

**Problem:** Using unchecked array access without verification.

```jai
// ❌ WRONG - Dangerous assumption
process :: (data: [] int, index: int) {
    value := data[index];  // What if index is out of bounds?
    // Process value
}
```

**Solution:** Check bounds or document assumptions clearly.

```jai
// ✅ CORRECT - Explicit bounds check
process :: (data: [] int, index: int) {
    if index < 0 || index >= data.count {
        log_error("Index out of bounds: %", index);
        return;
    }
    
    value := data[index];
    // Process value
}

// Or use assertions for debug builds
process :: (data: [] int, index: int) {
    assert(index >= 0 && index < data.count, "Index out of bounds");
    value := data[index];
}
```

## Unnecessary Polymorphic Dispatch

**Problem:** Using $T polymorphism when concrete types would suffice.

```jai
// ❌ WRONG - Unnecessary generic overhead
add :: (a: $T, b: T) -> T {
    return a + b;
}

// Used only with floats
result := add(1.0, 2.0);  // Creates specialized version unnecessarily
```

**Solution:** Use concrete types when the set of types is known and small.

```jai
// ✅ CORRECT - Simple and direct
add :: (a: float, b: float) -> float {
    return a + b;
}

// Only use polymorphism when truly needed
add_generic :: (a: $T, b: T) -> T {
    return a + b;  // Used with many different types
}
```

## Proper Placement of Notes
**Problem:** Using incorrect notes syntax.
```jai
// ❌ WRONG - this is the incorrect way to tag a function with a note.
@note
function :: () {
    // function body...
}
```
**Solution:** Place the note after the function body after the right curly brace.
```jai
// ✅ CORRECT - the function has been tagget with a note correctly.
function :: () {
    // function body...
} @note
```

## Using Variable from Outer Function
**Problem:** Attempting to use a variable from the outer function while within the inner function. Closures are not supported, so this is invalid code.
```jai
function :: () {
    a := 0;
    inner_function :: () {
        // ❌ WRONG - attempting to use a variable from the outer function.
        a += 1;
    }
    inner_function();
}
```

**Solution:** Pass the variable from the outer function to the inner function. Then modify it within the inner function.
```jai
function :: () {
    a := 0;
    inner_function :: (a: *int) {
        // ✅ CORRECT - pass the variable to the inner function.
        a.* += 1;
    }
    inner_function(*a);
}
```

## Capturing Values with Lambda Expression
**Problem:** Attempting to capturing values with Lambda Expression, but closures are not supported within Jai.
```jai
function :: () {
    // ❌ WRONG - attempting to use a variable from the outer function.
    a := 0;
    lambda :: () => a;
}
```

**Solution:** Pass the value into the lambda expression as a function parameter.
```jai
function :: () {
    // ✅ CORRECT - pass the variable to the inner function.
    a := 0;
    lambda :: (a) => a;
}
```

## Cannot Jump in Assembly
**Problem:** Attempting to use the `jmp` instruction in an `#asm` block.
```jai
#asm {
   // ❌ WRONG - Cannot use labels and jmp in assembly language.
   label:
   //
   jmp label;
}
```
**Solution:** Use the structured looping mechanisms to perform branching behavior.
```jai
// ✅ CORRECT - use the while loop to expression branching
while true {

}
```

## Asm Statement needs Semicolon
**Problem:** Not putting a semicolon in an assembly statement found in an `#asm` block.
```jai
#asm {
   // ❌ WRONG - missing a semicolon ';'.
   add x, y, z   // missing semicolon
}
```
**Solution:** .
```jai
#asm {
    // ✅ CORRECT - put a semicolon at the end of an assembly statement
    add x, y, z;
}
```

## Assembly AVX2 cannot be Referenced
**Problem:** Attempting to use the by-reference / by-value distinction so that the compiler can optimize some moves such that they can be avoided during code generation. However, only 128-bit xmm registers are supported. Due to LLVM complexity issues, ymm registers (256-bit SIMD registers) and zmm registers (512-bit SIMD registers) are NOT supported.
```jai
add :: (a: [8] float, b: [8] float) -> [8] float {
  // ❌ WRONG - Only 128-bit registers are supported.
  result := a;
  #asm AVX2 {
    addps.256 result, b;
  }
  return result;
}
```

**Solution:** Use 128-bit xmm registers, since those are only registers supported by the compiler.
```jai
add :: (a: [4] float, b: [4] float) -> [4] float {
  // ✅ CORRECT - use 128-bit xmm registers
  result := a;
  #asm {
    addps.128 result, b;
  }
  return result;
}
```