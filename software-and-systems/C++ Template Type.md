```C++
template<typename T>
void f(ParamType param);
```
It is a common to apply templated types to a function, because we may want to apply the same function to different types of data. 

The common misconception here is that when calling a templated type function, the type of the parameter will be deduced just once, and shared. The compiler actually deduce the type twice, once for T, and once for *ParamType*. They are often different, because *ParamType* often contains adornments like `const` or reference qualifier `&`. The following example illustrates a typical usage:
```C++
template<typename T>
void f(const T& param);             // ParamType is const T&

int main() {
	int x = 0;
	f(x);
}
```
In this function call, T is deduced to be int, and this is how we often expect the type deduction to happen. However, it is important to remember that the actual type deduced for T depends on not only on the type of *x*, but also the type of *ParamType*. There are three main cases:
**1. ParamType is a pointer or reference type, but not a universal reference.**
```C++
template<typename T>
void f(T& param);       // ParamType is a reference

int x = 27;             // x is an int
const int cx = x;       // cx is a const int
const int& rx = x;      // rx is a reference to a const int

f(x);           // T is int, ParamType is int&
f(cx);          // T is const int, ParamType is const int&
f(rx);          // T is const int, ParamType is const int&
```
- *cx* and *rx*, because they designate const value, *ParamType* which is a reference to it, is a reference to a const integer, `const int &` . So the **const object remains safe**.
- Even though *rx*'s type is a reference, *T* deduces this to a non-reference type. **Reference-ness is ignored during template type reduction**.
- Even for rvalue, the behaviours above uphold.
**2. ParamType is a universal reference**

**3. ParamType is neither a pointer nor a reference.**

