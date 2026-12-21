With C++, there are many ways in which the programmers can express their intent through code with no ambiguity, such as namespace, complex type declaration etc. For example, we may declare something like this:
```C++
namespace foo {
	namespace bar {
		class baz;
	}
}

std::shared_ptr<std::unordered_map<std::string, foo::bar::baz>> pShared; // Too verbose..
```
In C++98 and C, we resorted to using `typedef`, with such syntax:
```C++
typedef std::shared_ptr<std::unordered_map<std::string, foo::bar::baz>> ShrdPtrBaz;
```
But in modern C++, it is advantageous for a number of reasons to use an **alias declaration**, with `using` syntax, as follows:
```C++
using ShrdPtrBaz = std::shared_ptr<std::unordered_map<std::string, foo::bar::baz>>;
```

## Why `using` over `typedef`?
1. Templatisation
Consider the following example:
```C++
template<typename T>
using SPMap = std::shared_ptr<std::unordered_map<T, std::string>>;
// With the syntax above, we create a alias templates, synonymous for std::shared_ptr<std::unordered_map<T, std::string>>

SPMap<uint32_t> p_map;
```
Trying to achieve the same as above using `typedef` is more involved with having to declare a templatised struct with the `typedef` nested inside, as following:
```C++
template<typename T>
struct SPMap {
	typedef std::shared_ptr<std::unordered_map<T, std::string>> type;
};     // Not clear what this is trying to do.. unless the reader is familiar with the typedef hack

SPMap<uint32_t>::type p_map;

// Even worse, if we were to put this as a member variable..
template <typename T>
class foo {
private:
	typename SPMap<T>::type list;
}
```
Here we must be explicit with typename here because there is no way for the compiler to know whether `SPMap<T>::type` is a `typedef` or a member variable or a function. So we need to tell it that it is a type with `typename`.
