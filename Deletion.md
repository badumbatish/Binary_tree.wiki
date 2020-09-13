Deletion is one of the main operation that binary search tree can perform.

By definition, it deletes a node with a given value out of the tree. 

1) Node to be deleted is leaf: Simply remove from the tree.

2) Node to be deleted has only one child: Copy the child to the node and delete the child

3) Node to be deleted has two children: Find the minimum nodes of all the nodes in the right hand side of the node, copy that minimum node to the node to be deleted, then recursively delete the minimum node.

__Why__ recursively delete the minimum node and not just delete it using __delete__?

Because the minimum node might have a right child, in that case if we use __delete__ we will also unwillingly remove that right child.