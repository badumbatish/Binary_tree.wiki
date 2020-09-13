```C++
bin_node** bin_tree::search(bin_node* &node, int n)
```
Searching is one of the main operations that a binary search tree can perform.

By definition, it searches for a node with a given value in the tree. 

Pseudo-code:
```
If the current node is NULL, then conclude: can' find the node with the given value
If the current node has the same value: found the node with the given value
If the current node less than the value: search the left node
If the current node larger or equal to the value: search the right node 
```
Actual code: 
```C++
bool search(int n) { return search(root,n); } 

bin_node** bin_tree::search(bin_node* &node, int n) {
    if(node==nullptr) return nullptr;

    if(node->value==n) return &node;
    else if(n < node->value) return search(node->left,n);
    else return search(node->right,n);
}

```

The function takes in a reference of a pointer to a node and returns a pointer to a pointer of a node.

I did this because:
- I want to modify the incoming pointer to a node without relying on an outside element
- I think it looks a lot better than the [geeksforgeeks version](https://www.geeksforgeeks.org/binary-search-tree-set-1-search-and-insertion/).
***

## USAGE

```C++
#include <iostream>
#include "bin_tree.h"
int main()
{
    bin_tree tr;
    tr.add(2);
    bool hasTwo = tr.search(2);
    If(hasTwo==true) std::cout << "Yes" << std::endl;
    return 0;
}
```
Output:
```
Yes
```