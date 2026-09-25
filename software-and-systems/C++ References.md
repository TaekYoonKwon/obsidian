In modern C++, for essentially everything that a raw pointer used to do, we use a reference. A reference is an **alias for an existing value** and it is **NOT AN OBJECT**. 

Because it is strictly an alias, there is **no address associated** with the reference, and trying to get the address will return the address of the referent. There is no associated size of a reference. You can have millions of references on a 1kb stack with no optimisation, it will be fine. 
>[!INFO] Distinction with Pointers
>While functionally very similar, the distinction with pointer comes from the fact that a pointer is a distinct object and that it occupies memory.
>It is also possible for a pointer to point to another pointer, get the size of a pointer, etc.
>Because it is an alias to the object, it can **extend the lifetime of a temporary object** (prvalue) to the lifetime of the reference (within local scope).
>Because it is an alias to the object and it **cannot be rebinded**.
>A reference is guaranteed to refer to a valid object, **non-null**. `nullptr_t` is a pointer which points to nothing. A reference by definition cannot point to nothing. It is still possible for it to be an alias of a gibberish, but it must be an alias of something. Compiler can exploit this **non-null guarantee to optimise** the loop further.

Because a reference is an alias to an existing object, it must be assigned the object **at the time of construction**. However, it is still possible for a reference to be left referencing an object that no longer exists. 
>[!WARNING] Dangling Reference and Lifetime Extension
>If a reference can extend the lifetime of a temporary object, how can a reference ever be "dangling"? 
>There are many ways this could happen, but one possible way is that this extension of lifetime only applies to local scope. 
>```C++
>const int& returnByConstReference() {
>	return 5;
>	// this is basically int __temp = 5; return __temp;
>}
>int main() {
>	const int& ref{returnByConstReference()};
>	// INVALID!! Undefined behaviour	
>	std::cout << ref << std::endl; 
>}
>```
>
>This snippet of code demonstrates that returning by reference is similar to returning by pointer in a sense that both return the address of the object. In this context, when a reference to the integer literal 5 returns, the temporary object which the compiler created goes out of scope and in the caller's context, ref is now referring to the location where the integer literal used to be. 
>A bit more nuanced example: 
>```C++
>const int& returnByConstReference(const int& ref){
>	return ref;
>}
>int main(){
>	const int& ref1 { 5 };
>	std::cout << ref1 << std::endl; // this one is fine
>
>	const int& ref2 {returnByConstReference(5)};
>	std::cout << ref2 << std::endl; // this is NOT FINE
>}
>```
>Basically, for the first case, we have extended the lifetime of a temporary value (prvalue) 5, by assigning it the reference. It might appear as if the second function should exhibit the same behaviour. 
>When the second function is called, because the function call expects reference as a parameter, the compiler will create a temporary variable and pass in the memory address to the temporary variable. When the function returns, it returns the same memory address, instead of the actual object, which then ref2 follows to refer to the temporary object. However, this object that ref2 refers to does not register as a temporary value (prvalue). Instead it is an lvalue with an address. Lifetime extension only applies to prvalues, so it doesn't receive the lifetime extension. 

In most cases, the compiler will optimise the reference away by replacing all occurrences with the referent, if it can still find a referent within the local scope. But C++ standard does not mandate how a reference must be implemented - only the observed behaviours, and sometimes creating a storage for it is necessary to achieve the behaviour. 

