# RAII - Resource Acquisition Is Initialization

is a C++ programming technique which binds the life cycle of a resource that must be acquired before use (allocated heap memory, thread of execution, open socket, open file, locked mutex, disk space, database connection—anything that exists in limited supply) to the lifetime of an object.

When you initialize an object, it should already have
acquired any resources it needs (in the constructor).
When an object goes out of scope, it should release every
resource it is using (using the destructor).

This wiki page will show you where I use RAII technique to write this library and where I should have used RAII but I didn't.

RAII is basically using your constructor and destructor of your class to make sure you don't leak memory, rendering your program to crash.

- __Used in Bin_tree class (Main class used in library)__
```C++
private: 
    bin_node* root;
public:
    bin_tree() : root(nullptr) {}
    ~bin_tree() {
        delete root;
    }
```
In this case, I initialize the root node in the constructor and delete the root node in the destructor.  

This helps library user not have to deal with memory management themselves and help me avoid tricky leaks.

***


- __Not used in raw pointers (of Bin_node class)__

The discussion continued in [raw pointers](https://github.com/tanghocle123/Binary_tree/wiki/Why-raw-pointers)