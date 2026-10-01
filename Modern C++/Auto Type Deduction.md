In modern C++, it is often encouraged to use `auto` to reduce redundancies in type declarations and improve readability of the code. 
```C++
std::shared_ptr<int> w = std::make_shared<int>(); 
// or
auto w = std::make_shared<int>();
```
Important to note here is that the auto type deduction in C++ behaves almost exactly the same as the template type deduction except for one caveat. 

Here `auto` plays the role of `T` in the template, and we can put type specifiers like `const auto` and `const auto&&` etc so that it plays the role of `ParamType`. 
Just like the template type deduction, auto type deduction is also presented with three distinct cases.
### 1. The type specifier is a pointer or reference, but not a universal reference
### 2. The type specifier is a universal reference
### 3. The type specifier is neither a pointer nor a reference
```C++
auto x = 27;  // case 3
const auto cx = x; // case 3
const auto& rx = x; // case 1

// case 2
auto&& uref1 = x;    // x is an int and is an lvalue
                     // uref1 is an int&
auto&& uref2 = cx;   // cx is a const int and is an lvalue
                     // uref2 is a const int&
auto&& uref3 = 27;   // 27 is an int and is an rvalue.
					 // uref3 is an int&&
					 
void someFunc(int, double);   // someFunc is a function type
                              // type is void(int, double)
auto func1 = someFunc;        // func1 is decayed to a ptr.
							  // type is void(*)(int, double)
auto& func2 = someFunc;    // func2 is a ref to function type
						   // typs is void(&)(int, double)
```

Apart from the cases observed above, which operate identically, there is a case in which they differ, and this is intrinsically connected to how C++ initialises with `{}` and `()`. 
```C++
int x1 = 27;
int x2(27);
int x3 = { 27 };
int x4{ 27 };
```
All four syntaxes above are legal and they all yield an int with value 27. However, if we now use auto to deduce the type, they don't all have the same meaning anymore.
```C++
auto x1 = 27;      // type is int, value is 27
auto x2(27);       // same as above
auto x3 = { 27 };  // type is std::initializer_list<int> !!
                   // value is 27
auto x4{27};       // same as above for C++11, C++14
				   // C++17 correctly deduces to int

auto x5 = {2, 3, 6.0};// COMPILER ERROR
```
A special deduction rule for auto states that given a curly braced initialiser, the deduced type is `std::initializer_list` unless there is only one element. 
For  `x5`, the failure stems from the fact that the last element represents a float or double, but the compiler tries to deduce the curly braced initialiser to `std::initializer_list<T>`, expecting a uniform list of members. 

`std::initializer_list` is automatically constructed when the brace-enclosed initialiser list is used to list-initialise an object, and the corresponding constructor accepts an `std::initializer_list`. 
It is important to note that the braces-list by themselves is void of type. Until the context demands that the braces-list of object have a type, it will remain type-less. When we invoke auto type deduction with the curly braces, the explicit standard demands that the type of this is to be deduced to `std::initializer_list`.

>[!INFO] Single element initializer_list
>From C++17 however, having exactly one member in the curly braces, the compiler would deduce to the type that single member represents. 
>```C++
>	auto x{5};   // VALID
>	// auto y{10, 20}; // NOT VALID
>```
>But if you actually wish to make the type deduce to `std::initializer_list`, you could do the following:
>```C++
>	auto x = {10, 20};    // VALID
>```
>C++17 N3922 details that the direct initialisation, x{ 5 }; signals direct initialisation of a single object and the presence of an equal sign denotes that the RHS is a list. 

As opposed to the explicit rule which allows the deduction of the curly braces intiailizer to a `std::initializer_list`, template type deduction does not recognise it and will fail to compile. 

>[!WARNING] Using `auto` for the function return type
>It is perfectly legal to have the return parameter of a function be auto and let the compiler figure out the type compile time. 
>The catch is, this auto type deduction employs template type deduction, not auto type deduction. 
>The implication is that it cannot handle the `initializer_list` and and it may accidentally remove the reference of the type being returned and may return it as a copy. Make sure to use the arrow operator `->` to prevent such thing. 
>
>```C++
>template <typename Container>
>auto getFirst(Container& c) {
>	return c[0];     // if c[0] is an int&, auto strips & and
>	                // returns a copy instead.
>}
>template <typename Container>
>auto getFirst(Container& c) -> decltype(c[0]) {
>	return c[0];     // Now compiler knows, preserves exact type.
>}
>```
>The arrow operator is also useful for forward declarations in header files, so that the compiler can figure out what the returned type should be. This may only be useful when the templated type and the type that is being returned differs. 

