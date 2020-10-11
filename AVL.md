The Game Board API works hand in hand with data structures in the backend. The first of these to be implemented is the AVL tree.  See code [here](https://github.com/MaksimEkin/data-structures-game/tree/develop/game_board/avl).

## AVL Overview

The implementation of the AVL feature-set for the Data Structures Game is split between two classes in the backend -- the AVL class and a Handler class. The AVL class simply contains the structure expected from an AVL tree. Inserting, deleting, and rebalancing nodes is all done by AVL. The Handler class takes care of higher level house keeping tasks like tree generation (both from scratch and from deserializing an adjacency list). The Game Board API communicates with the data structure using the following functions. 

### Create a new AVL tree
```python
def avlNew(height, point_cap, debug=False):
	""" create new avl tree of height with max point value of point_cap """
```
This function will return the state of a randomly generated AVL tree. 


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

#### An example of using the adjacency_list and node_points

For example, take the following tree in value form...
```
R----35
     L----14
     |    L----3
     |    R----31
     |         L----28
     R----81
          R----94
```
Now, the same tree with node ID numbers instead of point values ...
```
R----4
     L----1
     |    L----2
     |    R----5
     |         L----6
     R----0
          R----3
```
The adjacency_list for the tree is:
```
adjacency_list, {'node4': ['node1', 'node0'], 
                 'node1': ['node2', 'node5'], 
                 'node2': [], 
                 'node5': ['node6'], 
                 'node6': [], 
                 'node0': ['node3'], 
                 'node3': []}
```
And the corresponding node points:
```
node_points {'node2': 3, 'node6': 28, 'node5': 31, 'node1': 14, 'node3': 94, 'node0': 81, 'node4': 35}
```