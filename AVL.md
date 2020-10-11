The Game Board API works hand in hand with data structures in the backend. The first of these to be implemented is the AVL tree.  See code [here](https://github.com/MaksimEkin/data-structures-game/tree/develop/game_board/avl).

## AVL Overview

The implementation of the AVL feature-set for the Data Structures Game is split between two classes in the backend -- the AVL class and a Handler class. The AVL class simply contains the structure expected from an AVL tree. Inserting, deleting, and rebalancing nodes is all done by AVL. The Handler class takes care of higher level house keeping tasks like tree generation (both from scratch and from deserializing an adjacency list). The Game Board API communicates with the data structure using the following functions. 

#### Create a new AVL tree
```python
avlNew(height, point_cap, debug=False):
```
This function will return the state of a randomly generated AVL tree. It requires two arguments to be passed: height & point_cap. Height will be the maximum height of the tree while point_cap will be the maximum point value of any node in that tree.

#### Take action on the AVL tree
```python
avlAction(command, state, debug=False):
```
This function allows an action to be taken on the tree. The command argument is the desired action while the state argument is a previously generated tree state. Please see the [AVL cards](https://github.com/MaksimEkin/data-structures-game/blob/develop/game_board/config.py) for currently supported actions.

#### Rebalance the AVL tree
```python
avlRebalance(state, debug=False)
```
This function, given a tree state, will rebuild the tree and balance it if it is unbalanced. The balanced tree state is returned.

### What is "state"?
The state of the tree includes all the information that can both reconstruct the tree as well as determine the state of the game. As returned from each of the functions listed above, this is a python dictionary with the following keys:

```
state['adjacency_list'] -- Tree in adjacency list format. As this is a binary tree, each node will be 
                           connected to either 0, 1, or 2 other nodes. It is important to note that
                           the node ids are used in the adjacency list and NOT the point values
state['node_points']    -- A map of id to point value
state['gold_node']      -- ID of the golden node
state['root_node']      -- ID of the root node
state['balanced']       -- Boolean that states whether tree is balanced
state['uid']            -- Seed for creating new IDs. Should be returned untouched
```
| Name           | Type                | Description                                                                                                                                                                                                              |
|----------------|---------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| adjacency_list | dictionary of lists | Tree in adjacency list format. As this is a binary tree, each node will be connected to either 0, 1, or 2 other nodes. It is important to note that the node ids are used in the adjacency list and NOT the point values |
|   node_points  |      dictionary     | A map of id to point value                                                                                                                                                                                               |
|    gold_node   |         int         | ID of the golden node                                                                                                                                                                                                    |
|    root_node   |         int         | ID of the root node                                                                                                                                                                                                      |
|    balanced    |       boolean       | Boolean that states whether tree is balanced                                                                                                                                                                             |
|       uid      |         int         | Seed for creating new IDs. Should be returned untouched                                                                                                                                                                  |

#### An example of using the adjacency_list and node_points

Take the following tree in value form...
``` python
R----35
     L----14
     |    L----3
     |    R----31
     |         L----28
     R----81
          R----94
```
Now, the same tree with node ID numbers instead of point values ...
``` python
R----4
     L----1
     |    L----2
     |    R----5
     |         L----6
     R----0
          R----3
```
The adjacency_list for the tree is:
``` python
adjacency_list  {'node4': ['node1', 'node0'], 
                 'node1': ['node2', 'node5'], 
                 'node2': [], 
                 'node5': ['node6'], 
                 'node6': [], 
                 'node0': ['node3'], 
                 'node3': []}
```
And the corresponding node points:
``` python
node_points {'node2': 3, 'node6': 28, 'node5': 31, 'node1': 14, 'node3': 94, 'node0': 81, 'node4': 35}
```

#### Breaking it down
A tree broken down into an adjacency_list and node_points can be easily recreated. First, start with the adjacency list. Due to the preorder traversal of the serialization, the first node in the adjacency_list will be the root of the tree. It's left and right children are given in the corresponding list. If two children are given, the first child will ALWAYS be the left child and the second one will ALWAYS be the right child. The adjacency_list can be unwound in a preorder traversal. A special case can arise when a parent node only has one child. It is not immediately obvious whether this is a right or left child. In this case, a search of node_points can be done to establish the relationship. For example, node5 has a child node6. Looking at node_points, node5 has a value of 31 and node6 has a value of 28. Thus it can be reasoned that node6 is the left child of node5.