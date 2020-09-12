Addition is one of the main operation that binary search tree can perform.

By definition, it adds a node with a given value into the tree. 

The 1st version of the library uses iterative functions for this operation. But later on I decided that it would be better if I use the recursive method and let the compiler optimize the recursive method with [tail recursion](https://stackoverflow.com/questions/310974/what-is-tail-call-optimization#:~:text=TCO%20(Tail%20Call%20Optimization)%20is,take%20no%20additional%20stack%20space.&text=This%20optimization%20can%20make%20recursive,stack%20space%2C%20rather%20than%20explode.)

The algorithm is something like this:
```
If current node is less then the given value, go left
If current node is larger or equal to, go right
If current node is NULL, set the value for that node and end.
```
Let's take a look at the actual code
```C++
void add(int n) { add(root,n); } // Wrapper function for actual function

bin_node** bin_tree::add(bin_node* &node, int n) { // Actual function
    if(node==nullptr) {
        node = new bin_node(n);
        return &node;
    }
    else if(n < node->value) return add(node->left,n);
    else return add(node->right,n);
}

```

The function takes in a reference of a pointer to a node and returns a pointer to a pointer of a node.

I did this because:
- I want to modify the incoming pointer to a node without relying on an outside element
- I think it looks a lot better than the [geeksforgeeks version](https://www.geeksforgeeks.org/binary-search-tree-set-1-search-and-insertion/).
***

## USAGE
#include "bin_tree.h"
```C++
int main()
{
    bin_tree tr;
    tr.add(2); // Adds 2 to the tree
    tr.add(1); // Adds 1 to the tree
    return 0;
}
``` 

