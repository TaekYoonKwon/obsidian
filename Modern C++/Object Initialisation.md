Many ways to initialise an object in modern C++:
```C++
int x(0);        // case 1: Parentheses
int y = 0;       // case 2: Equal sign
int z{0};        // case 3: braces, Also same as int z = {0};
```
For built-in types like `int`, `uint8_t` etc, the difference is negligible across the three cases, but the difference becomes nuanced when it comes to user-defined types. Braced initialisation (uniform initialisation) is introduced in C++11, which can (in theory) be *used anywhere and express everything*. 

Most instances of object initialisation can be covered by **braces initialisation**, where other cases may fail:
1. Default initialisation values for non-static members
```C++
class foo {
	int bar{0};     // OK
	int baz = 0;    // Also OK
	int buz(0);     // oof, ERROR
}
```
2. Initialisation of non-copiable objects
```C++
std::atomic<int> ai1{ 0 };    // OK
std::atomic<int> ai1(0);      // Also OK
std::atomic<int> ai1 = 0;     // oof, ERROR, but will still compile in C++17 due to [[Copy Elision]]
```
>[!NOTE] Non-copiable object
>Non-copiable object refers to those objects whose copy constructors are deleted, like so:
>```C++
>struc foo {
>	foo(const foo&) = delete;           // No copy constructor
>	foo& operator=(const foo&) = delte; // No copy assignment
>}
>```
>For `std::atomic`'s case, copy constructor and assignment are deleted because `std::atomic` is used to guarantee the atomicity of operation in a lock-free manner, which by allowing copy of atomic, there may be a multiple atomic objects pointing at the same memory address, which becomes impossible by design to guarantee atomicity without using `std::mutex`.
3. Rejecting narrowing conversion
```C++
double x,y,z;

int sum1{ x + y + z };   // COMPILER ERROR! double -> int
int sum2(x + y + z);     // OK, but are you really OK?
int sum3 = x + y + z;    // OK, but are YOU OK?
```
4. Immunity to C++ **Most Vexing Parse**
```C++
int main() {
	Foo w1(10);      // call Foo constructor with arg 10.
	Foo w2();        // Most Vexing Parse!! This declares a 
                 // function which returns a Foo object
	Foo w3{};        // Immune. 
}
``` 
>[!NOTE] Most Vexing Parse
>Most annoying parse.. Because who in their right mind would declare a function inside a function like this? The C++ compiler rules say **if a statement can be interpreted as a function declaration, it must be parsed as a declaration**. But by using `{}`, we ensure that the compiler is unambiguous about our intent to call the constructor with no arguments. 

