Addition is one of the main operation that binary search tree can perform.

By definition, it adds a node with a given value into the tree. 

The 1st version of the library uses iterative functions for this operation. But later on I decided that it would be better if I use the recursive method and let the compiler optimize the recursive method with [tail recursion](https://stackoverflow.com/questions/310974/what-is-tail-call-optimization#:~:text=TCO%20(Tail%20Call%20Optimization)%20is,take%20no%20additional%20stack%20space.&text=This%20optimization%20can%20make%20recursive,stack%20space%2C%20rather%20than%20explode.)

Let's take a look at the actual code
```C++
bin_node** bin_tree::add(bin_node* &node, int n) {
    if(node==nullptr) {
        node = new bin_node(n);
        return &node;
    }
    else if(n < node->value) return add(node->left,n);
    else return add(node->right,n);
}
int main()
{
    bin_tree tr;
    tr.add(2);
    tr.add(1);
    return 0;
}
```

The function takes in a reference of a pointer to a node and returns a pointer to a pointer of a node.

I did this because:
- I want to modify the incoming pointer to a node without relying on an outside element
- I think it looks a lot better than the geeksforgeeks version.

***

```C++
struct node* insert(struct node* node, int key) 
{ 
    /* If the tree is empty, return a new node */
    if (node == NULL) return newNode(key); 
  
    /* Otherwise, recur down the tree */
    if (key < node->key) 
        node->left  = insert(node->left, key); 
    else if (key > node->key) 
        node->right = insert(node->right, key);    
  
    /* return the (unchanged) node pointer */
    return node; 
} 
int main() 
{ 
    struct node *root = NULL; 
    root = insert(root, 50); 
    insert(root, 30); 
    insert(root, 20); 
    return 0;
}
```


