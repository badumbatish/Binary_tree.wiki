_Abstraction means displaying only essential information and hiding the details._

In this library's case, it means hiding:
- The implementation of binary search tree (BST) 's operations.
- Internal components that make up the BST.

Abstraction will help 
- User forget the low-level code.
- Change internal implementation of class independently without affecting the user.

In this library's case, it means:
- Through out multiple version of the library, the user can type the same line of code and sleep tight at night because the code will behave the same as the 1st version of the library.
- Testing becomes easier.
- Every test case that I write about the library, I don't have to rewrite them again just because I changed some minor details in my code.

__How do I do it?__
- Using access specifiers
