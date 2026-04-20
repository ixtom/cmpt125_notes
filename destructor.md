---
aliases: [destructors]
---

#terminology

## Definition
A special method that is *automatically* called when an object is deleted or goes out of scope (e.g. a local object in a function is deleted when the function ends). The programmer *cannot* explicitly call a destructor. 

Destructors "clean up" resources used by an object. They often work in coordination with [[constructor]]s: the [[constructor]] allocates the resources, and the [[destructor]] de-allocates them. 

For instance, a constructor might call `new` to allocate an array on the free store, and the destructor would call `delete[]` on that array to de-allocate it. This pattern of using a [[constructor]] and destructor to manage resources is called [[resource acquisition is initialization|resource acquisition is initialization (RAII)]].

Every object has exactly one destructor and never take input parameters. The name of the destructor is the same as the name of the class, with a `~` at the start.

If a class does not define a destructor, then C++ may create an implicit destructor for it (that does nothing).

## Example
```cpp
class Printer {
public:
	// default constructor
	Printer() {
		// ... code to turn on printer ...
	}
	
	// destructor
	~Printer() {
		// ... code to turn off printer ...
	}

	// ...
};
```
