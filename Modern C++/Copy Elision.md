Copy Elision refers to C++ compiler behaviour which omits unnecessary copy operation and instead constructs the object at the memory location directly. This is useful when creating a temporary object and invoke a copy constructor for another object.
```C++
class Demo {
public:
	Demo() { std::cout << "Constructor";}
	Demo(const Demo&) { std::cout << "Copy Constructor";}	
};

Demo CreateObject() {
	return Demo();
}

int main() {
	Demo obj = createObject();
	return 0;
}
```
>[!OUTPUT]
> `Constructor`

In the example above, output is `Constructor` and instead of creating a temporary `Demo` object then copying it to `obj` memory location, which the syntax may suggest, the compiler directly constructs `obj`, and the copy constructor is not called at all. This is **Copy Elision**, omitting unnecessary copy operations.

Copy Elision is mainly achieved through two main compiler optimisations:
## 1. RVO (Return Value Optimisation)
When a function returns a temporary object, the compiler skips the intermediate copy step and directly builds the object in the caller's space.
The example above exemplifies a use case of RVO. 
## 2. NRVO (Named Return Value Optimisation)
When a function creates a local object with a name, and returns it, instead of creating that object in the local scope of the function, the compiler creates the object directly at the returned location.  
```C++
class Demo {
public:
	Demo() { std::cout << "Constructor";}
	Demo(const Demo&) { std::cout << "Copy Constructor";}	
};

Demo CreateObject() {
	Demo temp{};     // Named local object
	return temp;     // NRVO applied!!
}

int main() {
	Demo obj = createObject();
	return 0;
}
```
>[!OUTPUT]
>`Constructor`

