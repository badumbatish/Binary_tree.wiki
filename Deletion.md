```C++
void bin_tree::remove(bin_node* &node,int n);
```

Deletion is one of the main operations that a binary search tree can perform.

By definition, it deletes a node with a given value out of the tree. 

Case 1) Node to be deleted is a leaf: Simply remove from the tree.

Case 2) Node to be deleted has only one child: Copy the child to the node and delete the child

Case 3) Node to be deleted has two children: Find the minimum nodes of all the nodes in the right-hand side of the node, copy that minimum node to the node to be deleted, then recursively delete the minimum node.


***

Why recursively delete the minimum node and not just delete it using delete?

Because the minimum node might have a right child, in that case, if we use __delete__ we will also unwillingly remove that right child.

***

__Case 1__: Node to be deleted is a leaf

Pseudo-code:
```
if(node has no children)
    delete node
```
Actual code
```C++
if((*link)->left==nullptr && (*link)->right==nullptr) {
    delete *link;
    *link=nullptr;
    return;
}
```
After _delete_, I always set the pointer to _nullptr_ to avoid double deletion on the same address
***

__Case 2__: Node to be deleted has only 1 child.

Pseudo-code:
```
child = only child of the current node
copy content of child to the current node
delete the child
```
Actual code
```C++
else if(!((*link)->left) || !((*link)->right)) {
	bin_node* temp;
	if((*link)->left) temp=(*link)->left;
	else temp=(*link)->right;
	
	((*link)->value)=(temp->value);
	((*link)->left)=(temp->left);
	((*link)->right)=(temp->right);
	temp->left=nullptr;
	temp->right=nullptr;
	delete temp;
	return;
}
```
I didn't set temp to _nullptr_ because
- temp is a local variable
- I don' have to worry about temp being double deleted because the library is a closed system, temp is guaranteed to be fully got rid of.
***

__Case 3__: Node to be deleted has 2 children.

Pseudo-code:
```
minimum = find_minimum_child_of(the right hand child)
copy content of the minimum to the current node.
recursively remove the minimum
```

Actual code:
```C++
else {
    bin_node** minimum = bin_tree::min((*link)->right);
    (*link)->value = (*minimum)->value;
    remove((*minimum),(*minimum)->value);
    return;
}
```
