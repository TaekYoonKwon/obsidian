We often process `&&` qualifier as an rvalue reference, reference to an rvalue. It is important to remember that it can also represent a **universal reference** which can *bind to literally anything*. 
- `const` or non-`const`
- `volatile` or non-`volatile`
- lvalue reference or rvalue reference

Two contexts in which universal reference becomes relevant:
## Function Template Parameter
Recall [[Template Type Deduction]]
```C++
template<typename T>
void f(T&& param);
```

## **auto** Declaration
```C++
auto&& var2 = var1;
```