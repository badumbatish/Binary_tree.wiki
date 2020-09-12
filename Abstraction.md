# _Abstraction means displaying only essential information and hiding the details._

In this library's case, it means hiding:
- The implementation of binary search tree (BST) 's operations.
- Internal components that make up the BST.

Abstraction will help 
- Library has less errors.
- User forget the low-level code.
- Change internal implementation of class independently without affecting the user.

In this library's case, it means:
- Preventing users from accidentally destroy the whole program using my library.
- Through out multiple version of the library, the user can type the same line of code and sleep tight at night because the code will behave the same as the 1st version of the library.
- Testing becomes easier.
- Every test case that I write about the library, I don't have to rewrite them again just because I changed some minor details in my code.

### __How do I do it?__
- __Using access specifiers for member methods__

I have most of my subroutine functions private and functions that the user use public. The public functions will use the private functions to make the library work.
For example: 

```C++
public:
    bin_node** add(int n) { return add(root,n); }
```

In this example, I introduce add(int n) to the users without telling them to input the root node of the tree; therefore help them forget low level code and when I change (maybe) the parameters of the private function add(bin_node* &node, int n), the users will not be affected.
_The overloading part wasn't necessary._

- __Using access specifiers for member, constructors and destructors__

There is a small class named __bin_node__ that is only designed for internal use. And to make sure that the user don't use this class to code up some custom trees of their own and break their own program. I add __private__ specifiers to all of __bin_node__'s member and member method, use __friend__ specifiers to allow only __bin_tree__ to use the class.

```C++
class bin_node {
    int value;
    bin_node* left =nullptr;
    bin_node* right=nullptr;
    bin_node() {}
    bin_node(int n) {
        value=n;
    }
    ~bin_node() {
        delete left;
        delete right;
    }
    friend class bin_tree;
};
```

***

_At the time I wrote this wiki, I had already realized if I were to write another library (maybe Red Black Tree) and have to use the __bin_node__ again, this approach would suck._

_It will be better to make the constructors and destructors __protected__, then derive from the class for the new library._

_More flaws are discussed in __RAII__ and __raw pointers___