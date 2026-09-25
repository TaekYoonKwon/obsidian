Each C++ expression is characterised by two independent properties. A type and a value category. Value category creates distinction in how compiler recognises the role of the value in the context and this dates back to C and CPL. 

When we write assignment statements:
```C++
int main(){
	int x{};
	
	x = 5; // valid
	5 = x; // invalid
	
	return 0;
}
```

Clearly the first assignment operation is valid while the second is not. How does the compiler know that the second operation is invalid? The compiler essentially looks at the **value category** of an expression, which indicates whether an expression resolves to a value, function or an object.

There are roughly 5 value categories in modern C++:
### lvalue
This expression evaluates to an identifiable object or function. By identity, here we mean that an entity can be differentiated from other similar entities by comparing the memory address in which they reside. This means they can be accessed via their identifier, reference, pointer and typically they last longer than a single expression or statement.
Often lvalue gets simplified to just being "a variable", which is not entirely wrong, but just a subset of what lvalue truly means.
### rvalue
This is an expression which aren't identifiable and must be used immediately within the scope of the expession. Usually they are string literals and the return value of functions. 
### glvalue

### prvalue
### xvalue