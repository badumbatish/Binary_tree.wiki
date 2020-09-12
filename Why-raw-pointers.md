This page discusses why I use raw pointers and why I should have used smart pointers

__Why I use raw pointers__

At first when I started writing this library, I thought to myself, this will be a closed system, I can control all the aspect of this library, therefore leakage won't be possible and everything will be fine and dandy.

That is true, I managed to code up the whole thing with zero leaks.

__But__, coding is not just about that, it is also about scalability and maintainability, what if I want to give the user a pointer to pointer to a node that I just added to the tree like

```C++
    bin_node** add(int n) { return add(root,n); }
```
and they just happens to change the address of that the pointers points to. Uh oh some leaks here. Whereas if I use smart pointers from the beginning, I wouldn't be so worried about this kind of stuff, and scaling and maintaining the library would be easier.