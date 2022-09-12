A node is a structure which may contain a value, a condition, or represent a separate data structure (which could be a tree of its own). Each node in a tree has zero or  more child nodes, which are below it in the tree (by convention, trees grow down, not up as they do in nature). A node that has a child is called the child's parent node (or ancestor node, or superior). A node has at most one parent.

Nodes at the bottom most level of the tree are called leaf nodes. Since they are at the bottom most level, they do not have any children. They are also referred to as terminal nodes.

The height of a node is the length of the longest downward path to a leaf from that node. The height of the root is the height of the tree. The depth of a node is the length of the path to its root (i.e., its root path). This is commonly needed in the manipulation of the various self balancing trees, AVL Trees in particular. Conventionally, the value -1 corresponds to a subtree with no nodes, whereas zero corresponds to a subtree with one node.

The topmost node in a tree is called the root node. Being the topmost node, the root node will not have parents. It is the node at which operations on the tree commonly begin  (although some algorithms begin with the leaf nodes and work up ending at the root). All other nodes can be reached from it by following edges or links. (In the formal definition, each such path is also unique). In diagrams, it is typically drawn at the top. In some trees, such as heaps, the root node has special properties. Every node in a tree can be seen as the root node of the subtree rooted at that node.

An internal node or inner node is any node of a tree that has child nodes and is thus not a leaf node.
 
A subtree of a tree T is a tree comprised of a node in T and all of its descendants in T. (This is different than the formal definition of subtree used in graph theory.) The subtree corresponding to the root node is the entire tree; the subtree corresponding to any other node is called is a proper subtree (in analogy to the term proper subset).
 
## Ordering

There are two basic types of trees. In a recursive tree or unordered tree, a tree is a tree in a purely structural sense — that is to say, given a node, there is no order for the children of that node.  A tree on which an order is imposed — for example, by assigning different natural numbers to each edge leading to a node's children — is called an edge-labeled tree or an  ordered tree with data structures built upon them being called ordered tree data structures.
 
## Trees as graphs
 
In graph theory, a tree is a connected acyclic graph. A rooted tree is such a graph with a vertex singled out as the root. In this case, any two vertices connected by an edge inherit a parent-child relationship.
    
## Common operations

* Enumerating all the items
* Enumerating a section of a tree
* Searching for an item (requires an identity function passed as an argument)
* Adding a new item at a certain position on the tree ( a node can only be added to a parent node)
* Deleting an item
* Removing a whole section of a tree (called pruning)
* Adding a whole section to a tree (called grafting)
* Finding the root for any node (or roots , a node can have many roots)
* Tree traversal (BFS, DFS)