This wiki page describes the (code) style guide for the ARA-SIM project. 

### Indent
We use 4 Spaces per level of indentation. 

### Variables
Class members should begin with a lower m (for member) followed by an upper letter which states the purpose of the member, e.g.
```c++
int mCounter;
```

Parameters of functions should begin with a lower p (for parameter) followed by an upper letter which states the purpose of the parameter, e.g.

```c++
void SomeClass::someFunction(int pCounter){ ...
```

### Pointers
Avoid the usage of NULL. Bjarne Stroustroup explained it briefly over [here][1]. The new C++ standard introduces a typesafe variant of NULL called nullptr. Use nullptr over NULL.

[1]: http://www.stroustrup.com/bs_faq2.html#null

### Exceptions