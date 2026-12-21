`decltype` is an operator which inspects the declared type of an entity. Conceptually it is straightforward and works as expected:
```C++
const int i = 0;        // decltype(i) is const int
bool f(const Widget& w) // decltype(f) is bool(const Widget&)

struct Point {
	int x, y;
};                      // decltype(Point::x) is int
                        // decltype(Point::y) is int
                        
Widget w;               // decltype(w) is Widget;
f(w) ...                // decltype(f(w)) is bool

std::vector<int> v;     // decltype(v) is std::vector<int>
v[0] ...                // decltype(v[0]) is int&

```

The primary use of `decltype` in C++ is to declare function templates where the *function's return type depends on it's parameter type T*. A typical example of this is when we write a function that indexes a container, like `std::vector` or `std::deque`, then returns the indexed result. So in this case, the type template for the function differs the type being returned, but with `decltype` being performed on the individual member, the type being returned can be deduced.
```C++
template <typename Container, typename Index>
auto authAndAccess(Container& c, Index i) -> decltype(c[i])
{
	authenticate();
	return c[i];
}
```
Here we note that we use auto for the return type, and recall that this uses [[Template Type Deduction]], not [[Auto Type Deduction]] rules. But to put this function in a header file without the full definition, we must allow the compiler to figure out the actual type being returned. We cannot have this return type precedes the function itself, because c and i have not been declared, so we must use *trailing return type* with **->**. 

>[!INFO] Templated parameter function declaration in headers
> In practice, because the compile must see the full definition of the function to generate each template being instantiated, it is a standard practice to put the entire function body content into the header file, in which case there is no need for the trailing return type.

Also recall from [[Template Type Deduction]], that reference-ness is ignored, and the implication of this is that member-access `operator[]` typically returns a reference to `decltype(c[i])`, but the type deduction will remove the reference-ness and will return by value instead. Suppose we try an operation as below.

```C++
std::deque<int> d;

authAndAccess(d, 5) = 10;   // COMPILER ERROR!!
```

This fails because, the auto return type, with template type deduction rules, strips the reference-ness of `d[5]` and is treated as an rvalue instead of an lvalue reference, so trying to assign a value to an rvalue is illegal. 

To get around this issue, we must tell the compiler to not apply the rules of template type deduction, but `decltype`. Below makes this relationship explicit:
```C++
template<typename Container, typename Index>
decltype(auto) authAndAccess(const Container& c, Index i)
{
}
```
`decltype(auto)` essentially reinforces that the returned type must be deduced at the compile time (`auto`), but re-resolve it using the deduction rules of `decltype`. This technique can also be applied in trying to conserve const-ness and reference-ness during [[Auto Type Deduction]], like so:

```C++
Widget w;
const Widget& cw = w;

auto myWidget1 = cw;
// decltype(myWidget1) is Widget

decltype(auto) myWidget2 = cw;
// decltype(myWidget2) is const Widget&
```

Just for the sake of completing the example from above with `authAndAccess`, we will also look at handling the rvalue reference being passed as a parameter:
```C++
std::deque c;
authAndAccess<std::deque, int>(c.reverse(), 5)
```
But our function signature only explicitly accepts lvalue reference to the container `Container&`. To accept rvalue reference to the container as well, we modify the function signature as the following:
```C++
template<typename Container, typename Index>
decltype(auto) authAndAccess(Container&& c, Index i) {
	authenticate();
	return c[i];
}
// TRAP!!! c[i] will be treated as an lvalue reference
// even if rvalue reference was taken as the parameter.
// So we use std::forward to conserve the rvalue-reference
// -ness

template<typename Container, typename Index>
decltype(auto) authAndAccess(Container&& c, Index i) {
	authenticate();
	return std::forward<Container>(c)[i];
}
```
`std::forward` is essentially `static_cast<T&&>`, and with reference overloading rules in C++, having this applied to an lvalue reference keeps the reference unaffected, while rvalue reference, will successfully be converted back to rvalue reference. 
The reason that we conserve the rvalue reference-ness is important is because the member access `operator[]` typically have different implementation for `&` and `&&`, because the former assumes the member is already allocated in the memory while the latter cannot make the same assumption. For a typical rvalue reference, as soon as the program exits the scope, the temporary variable will go out of scope and if the `operator[]` naively returned a reference, it will be dangling. 
